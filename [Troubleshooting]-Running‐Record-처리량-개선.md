### 성능 개선 전
- **평균 응답 시간**: 6130 ms
- **최소 응답 시간**: 176 ms
- **최대 응답 시간**: 11800 ms
- **표준 편차**: 899.64 ms
- **에러율**: 0% (안정적)
- **처리량**: 15.5 요청/초

기존 API는 에러율은 안정적이었지만, 초당 처리량이 15.5건에 불과해 요구 기준인 200건에 크게 못 미쳤습니다.

#### 주요 병목 지점
가장 시간이 많이 소요된 단계는 **집계 자료 수집** 단계였습니다.

```java
public RunningRecordEventDto setRunningRecordEventDto(RunningRecord runningRecord) {
	RunningRecordEventDto runningRecordEventDto = RunningRecordEventDto.from(runningRecord);
	List<RunningRecord> userRecords = runningRecordRepository.findByUserId(runningRecord.getUserId());

	double totalDistance = 0;
	double sumPace = 0;
	Duration totalTimer = Duration.ZERO;

	for(RunningRecord record : userRecords) {
		totalDistance += record.getDistance();
		sumPace += record.getPace();
		totalTimer.plus(record.getTimer());
	}
	double avgPace = sumPace / userRecords.size();

	runningRecordEventDto.setTotalDistance(totalDistance);
	runningRecordEventDto.setTotalTimer(totalTimer);
	runningRecordEventDto.setAvgPace(avgPace);

	return runningRecordEventDto;
}
```

- **문제점**: 유저의 모든 레코드를 DB에서 조회한 후, 애플리케이션에서 직접 집계를 수행하는 방식은 성능 저하를 초래했습니다.

### 개선 방법
애플리케이션에서 수행하던 집계 연산을 **DB에서 직접 집계**하는 방식으로 전환하였습니다.

```java
public interface RunningRecordStats {
	Double getTotalDistance();
	Double getTotalTimerSeconds();
	Double getAvgPace();
}

public interface RunningRecordJpaRepository extends RunningRecordRepository, JpaRepository<RunningRecord, UUID> {
	@Query(value = """
		SELECT
			COALESCE(SUM(distance),0) AS totalDistance,
			COALESCE(SUM(timer),0) AS totalTimerSeconds,
			COALESCE(AVG(pace),0) AS avgPace
		FROM p_running_record
		WHERE user_id = :userId
		AND is_deleted = false
	""", nativeQuery = true)
	RunningRecordStats findUserStatsByUserId(UUID userId);
}

public RunningRecordEventDto setRunningRecordEventDto(RunningRecord runningRecord) {
	RunningRecordEventDto runningRecordEventDto = RunningRecordEventDto.from(runningRecord);

	RunningRecordStats userStats = runningRecordRepository.findUserStatsByUserId(runningRecord.getUserId());

	double totalDistance = userStats.getTotalDistance();
	long totalTimerSeconds = userStats.getTotalTimerSeconds().longValue();
	Duration totalTimer = Duration.ofNanos(totalTimerSeconds);
	double avgPace = userStats.getAvgPace();

	runningRecordEventDto.setTotalDistance(totalDistance);
	runningRecordEventDto.setTotalTimer(totalTimer);
	runningRecordEventDto.setAvgPace(avgPace);

	return runningRecordEventDto;
}
```

### 성능 개선 후
- **평균 응답 시간**: 280 ms
- **최소 응답 시간**: 16 ms
- **최대 응답 시간**: 975 ms
- **표준 편차**: 115.79 ms
- **에러율**: 0% (안정적)
- **처리량**: 278.2 요청/초

개선 후 초당 처리량이 **기존 15.5건 → 278.2건**으로 약 **18배 향상**되며, 요구 성능 기준을 충족하게 되었습니다.

