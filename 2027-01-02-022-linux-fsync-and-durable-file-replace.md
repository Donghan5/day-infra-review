---
review_id: "022"
date: 2027-01-02
domain: systems
topic: "Linux fsync and Durable File Replacement"
difficulty: intermediate
prerequisites: ["Linux file descriptors", "System calls", "Filesystem and directory entries"]
related_topics: ["Page cache", "Writeback", "fsync", "Atomic rename", "Crash consistency"]
estimated_minutes: 15
---

# #022 Linux에서 파일 저장이 완료되는 시점

설정 파일을 갱신한 프로세스가 성공을 반환했다. 바로 다음 읽기에도 새 설정이 보였다. 그 직후 전원이 끊겼다면 디스크에서 어떤 상태로 복구될까? 이번 회차에서는 **독자에게 새 파일이 보이는 시점**과 **장애 후에도 복구할 수 있는 시점**을 구별한다.

## 1. 학습 목표

- 버퍼드 쓰기에서 사용자 공간, 페이지 캐시, 저장장치 사이의 상태 변화를 설명한다.
- 파일 `fsync`, `rename`, 디렉터리 `fsync`가 각각 보호하는 상태를 설명한다.
- ACK 직후 전원 장애가 발생하는 사례에서 확인할 증거를 선택한다.

## 2. 선수 지식

파일 디스크립터(file descriptor)는 열린 파일을 참조하는 핸들이다. 디렉터리 엔트리(directory entry)는 이름을 파일에 연결한다. 같은 이름을 새 파일에 연결해도 이전 파일을 이미 열어 둔 프로세스는 기존 파일을 계속 읽을 수 있다. [Linux rename(2)](https://man7.org/linux/man-pages/man2/rename.2.html)

## 3. 해결하려는 문제

설정 파일을 제자리에서 비우고 다시 쓰면, 동시에 읽는 프로세스가 빈 파일이나 중간 상태를 볼 수 있다. 임시 파일을 완성한 뒤 이름을 바꾸면 새로 여는 독자에게 완성된 파일을 한 번에 노출할 수 있다. 전원 장애 후에도 그 교체가 남아야 한다면 변경된 파일 내용과 이름 연결을 각각 동기화해야 한다. [Linux fsync(2)](https://man7.org/linux/man-pages/man2/fsync.2.html)

## 4. 핵심 개념

| 연산 또는 상태 | 관측 가능한 효과 |
|---|---|
| 애플리케이션 버퍼의 `flush()` | Python 같은 런타임에서 대기 중인 데이터를 커널 쓰기 경로로 보낸다. |
| 버퍼드 `write()` 성공 | 반환된 바이트 수만큼 커널이 수락했다. 수정된 페이지가 페이지 캐시(page cache)에 남아 있을 수 있다. |
| `fsync(file_fd)` 성공 | 해당 파일의 수정 데이터와 관련 메타데이터를 동기화한다. |
| 같은 파일시스템의 `rename()` | 기존 대상 이름을 원자적으로 교체한다. 이미 열린 이전 파일의 핸들은 유효하다. |
| `fsync(dir_fd)` 성공 | 이름 변경이 일어난 디렉터리의 엔트리를 동기화한다. |

이 문서는 일반적인 Linux 버퍼드 I/O와 파일·디렉터리 동기화를 지원하는 로컬 파일시스템을 전제로 한다. [Linux write(2)](https://man7.org/linux/man-pages/man2/write.2.html), [Linux fsync(2)](https://man7.org/linux/man-pages/man2/fsync.2.html)

## 5. 내부 작동 원리

1. **쓰기** — 일반 파일에 쓴 내용은 커널의 페이지 캐시를 수정할 수 있다. 디스크에 아직 반영되지 않은 수정 페이지를 더티 페이지(dirty page)라고 한다.
2. **쓰기 반영(writeback)** — 커널은 백그라운드에서도 더티 페이지를 저장장치로 보낸다. 디스크 반영 시점을 애플리케이션의 쓰기 성공 응답과 연결하려면 명시적 동기화가 필요하다.
3. **파일 동기화와 공개** — 대상과 같은 디렉터리에 임시 파일을 만든다. 전체 내용을 쓴 뒤 런타임 버퍼를 비우고 파일에 `fsync`를 호출한다. 성공하면 `rename`으로 대상 이름을 교체한다.
4. **디렉터리 동기화** — 부모 디렉터리에 `fsync`를 호출하고 성공을 확인한 뒤 호출자에게 저장 완료를 응답한다. 이 흐름은 파일시스템부터 저장장치까지 동기화 요청이 정상적으로 이행되는 환경을 전제로 한다. [Linux kernel — VM sysctl](https://docs.kernel.org/admin-guide/sysctl/vm.html), [Linux fsync(2)](https://man7.org/linux/man-pages/man2/fsync.2.html)

## 6. 다른 기술과의 관계

- 파일시스템 저널링(journaling)은 장애 후 파일시스템 구조의 복구에 관여한다. 어떤 애플리케이션 갱신을 완료로 응답할지는 파일시스템의 동기화 계약을 기준으로 정한다.
- 데이터베이스의 WAL(write-ahead log)은 여러 변경의 복구 순서를 다룬다. 이 회차의 파일 교체는 파일 하나를 공개하는 범위다.
- 컨테이너에서 영속 볼륨을 쓰는 경우 실제 저장 계층의 동기화 동작과 백업·복제의 복구 범위를 확인한다.

## 7. 실무 예시

한 프로세스가 JSON 설정 스냅샷을 생성하고 여러 워커가 경로를 새로 열어 읽는다. `rename` 전까지 새 독자는 기존 파일을 열고, 그 뒤에는 새 파일을 연다. 이전 파일을 열어 둔 워커는 변경을 반영하려면 다시 열어야 한다. `rename`과 디렉터리 동기화 사이에 장애가 발생하면 실행 중 보였던 이름 변경이 복구 후에도 남을지 보장할 수 없다.

## 8. 도입 기준

프로세스가 설정 유효성을 검증한 뒤 하나의 파일로 공개하면서 성공 응답 이후 전원 장애도 견뎌야 한다면 이 순서를 적용한다. 손실되어도 원본에서 다시 만들 수 있는 캐시는 복구 비용에 따라 동기화를 생략할 수 있다. 여러 쓰기 프로세스나 여러 파일의 원자적 갱신이 필요하면 동시성 제어와 트랜잭션 요구사항을 별도로 검토한다.

## 9. 대안과 트레이드오프

| 선택 | 적합한 조건과 비용 |
|---|---|
| 재생성 가능한 캐시 | 쓰기 지연을 줄인다. 장애 후 재생성 시간과 원본 의존성을 받아들여야 한다. |
| 파일·디렉터리 동기화를 포함한 교체 | 작은 스냅샷에 적합하다. 동기화 지연이 성공 응답에 반영되고 임시 파일 공간이 필요하다. |
| 트랜잭션 저장소 | 여러 레코드의 변경을 하나의 단위로 복구해야 할 때 적합하다. 운영·백업 비용이 생긴다. |

쓰기 빈도가 높으면 여러 변경을 묶고 마지막에 저장 완료를 응답하는 방식도 고려할 수 있다. 묶음 크기가 커질수록 첫 변경의 응답 대기 시간도 커질 수 있다.

## 10. 장애 분석

1. **증상** — 성공 응답 뒤 재부팅했더니 이전 설정이 보인다.
2. **초기 관측** — 응답 직전의 시스템 호출 순서와 결과를 기록한다.
3. **가설** — 파일만 동기화하고 디렉터리를 동기화하지 않았거나, 동기화 실패 뒤에도 성공을 응답했다.
4. **검증** — `strace`에서 임시 파일에 대한 동기화, 성공한 이름 교체, 부모 디렉터리 동기화가 응답 전에 끝났는지 확인한다. 호출이 모두 성공했다면 실제 파일시스템과 저장장치의 동기화 계약을 확인한다.
5. **조치** — 누락된 단계나 오류 처리를 수정하고, 장애 직전의 응답 여부와 복구 결과를 대조한다. 프로세스만 종료하는 테스트는 애플리케이션 장애를 검증하며, 전원 차단 시나리오는 별도의 환경에서 재현한다.

## 11. 실습과 검증

Linux에서 Python 3과 `strace`로 임시 디렉터리 안의 파일 하나를 교체한다. 동일 디렉터리에 임시 파일을 두면 교체 경로가 같은 파일시스템에 놓인다.

```bash
strace -qq -yy -e trace=write,fsync,rename,renameat,renameat2 python3 - <<'PY'
import os
from pathlib import Path
from tempfile import TemporaryDirectory

with TemporaryDirectory() as workdir:
    root = Path(workdir)
    target = root / "state.json"
    target.write_text('{"generation": 1}\n', encoding="utf-8")
    staged = root / "state.next"
    with staged.open("x", encoding="utf-8") as file:
        file.write('{"generation": 2}\n')
        file.flush()
        os.fsync(file.fileno())
    os.replace(staged, target)
    directory = os.open(root, os.O_RDONLY | os.O_DIRECTORY)
    try:
        os.fsync(directory)
    finally:
        os.close(directory)

    assert target.read_text(encoding="utf-8") == '{"generation": 2}\n'
    assert not staged.exists()
    print("replacement complete")
PY
```

`state.next`에 대한 `write`와 `fsync`, 이름 교체, 부모 디렉터리 `fsync`, 출력 순으로 관찰한다. 초기 상태 생성과 최종 출력의 `write`도 표시될 수 있다. Python 파일 교체 코드는 실행해 정상 결과를 확인했다. 실행 환경의 ptrace 제한으로 strace 출력은 직접 관측하지 못했으며, 위 호출 순서는 예상 결과다. 전원 장애 복구는 이 실습의 범위에 포함되지 않는다.

## 12. 간격 반복

- **6일 전 #016** — cgroup CPU 시간 예산에서 애플리케이션의 진행 상태와 커널의 자원 상태를 각각 관측했던 이유를 떠올린다. [CPU 요청·제한](2026-12-27-016-kubernetes-cpu-requests-limits.md)
- **연결 복습 #017** — 컨테이너가 OOM으로 종료된 경우와 노드 전원 장애에서 페이지 캐시의 생존 조건이 어떻게 다른지 설명한다. [Kubernetes 메모리 제한과 OOM](2026-12-28-017-kubernetes-memory-limits-and-oom.md)

## 13. 능동 회상

1. 쓰기 직후 다른 프로세스가 새 내용을 읽었다. 디스크 반영 여부를 어떻게 판단하는가?
2. 파일 동기화와 이름 교체가 성공한 후 디렉터리 동기화에서 오류가 났다. 저장 완료 응답을 어떻게 처리하겠는가?
3. 이전 파일을 열어 둔 워커와 교체 뒤 새로 연 워커는 각각 어느 내용을 읽는가?
4. 초당 100번 갱신할 때 동기화 횟수를 줄이면서 응답 이후의 내구성을 유지하려면 어떤 조건으로 묶겠는가?

## 14. 기술 면접 질문

- 두 프로세스가 같은 파일에 설정을 반영한다. 각 교체가 원자적으로 보이더라도 한쪽 변경이 사라질 수 있는 경로와 대응을 설명하라.
- 장애 시험 중 이전 버전 혹은 다음 버전만 복구된다는 요구가 있다. 어떤 시점에 실패를 주입하고 성공 응답 여부를 어떻게 기록하겠는가?

## 15. 핵심 정리

- `write` 성공 뒤에도 데이터가 페이지 캐시에 남아 있을 수 있다.
- 파일 `fsync`, 원자적 이름 교체, 부모 디렉터리 `fsync`가 각각 내용, 공개 시점, 이름 연결의 내구성을 다룬다.
- 저장 완료를 응답하기 전에 동기화 결과를 확인한다.

## 16. 출처

- [Linux write(2)](https://man7.org/linux/man-pages/man2/write.2.html)
- [Linux fsync(2)](https://man7.org/linux/man-pages/man2/fsync.2.html)
- [Linux rename(2)](https://man7.org/linux/man-pages/man2/rename.2.html)
- [Linux kernel — VM sysctl](https://docs.kernel.org/admin-guide/sysctl/vm.html)
