# 버그 기록

## B-001 2026-12-14 Windows 빌드에서 unzip 없음
- 파일: .github/workflows/build.yml
- 증상: 12-14 정기 빌드의 windows-latest 작업이 `unzip: command not found`(exit 127)로 실패, release 건너뜀
- 원인: windows-latest 실행 환경의 Git Bash 에서 `unzip` 이 빠짐(Linux GNU tar 는 zip 을 못 풀어 tar 로 대체 불가)
- 고친 곳: ffmpeg·deno zip 해제를 `python -m zipfile -e` 로 교체(setup-python 다음 단계라 세 OS 공통)
- 재발 방지: 실행 환경에 없을 수 있는 외부 해제 도구 대신 python 표준 라이브러리 사용 — 확인 `! grep -nw unzip .github/workflows/build.yml`
