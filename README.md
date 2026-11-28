# noteblock-audit-keys: mcvps audit log public pin / 감사 로그 공개 고정점

## English

Independent public pin for the audit log of the noteblock.kr Minecraft servers (mcvps-audit v1). Every audited
server signs its records; a collector on our 8GB VPS checkpoints them every minute; a separate witness at home
(rpi1) verifies and countersigns every checkpoint, gets FreeTSA RFC 3161 timestamps and publishes them. This
repository holds only public data: the key registry and the hash of every checkpoint the witness cosigned. No player
data, IPs or records are here. Written by audit-witness, pushed by its `mirror_push.py`. Append-only: files are only
added to, never rewritten (except `keys.json`, `head.txt` and this README, the current values), so the git history
shows when each line was first published.

- `keys.json`: current key registry, serial 1, SHA-256 of its JCS bytes `87c1f7b79701e0cbedd5e577551452c6e1b93fa8aa9656d85d40646a3fb8425c`;
  `keys/<sha256>.json`: every registry version.
- `checkpoints/<YYYY-MM-DD>.txt`: `<id> <hash>` of every witnessed checkpoint, by UTC day of the checkpoint.
- `tsa/index.jsonl`: FreeTSA RFC 3161 tokens (`id`, `ckpt_hash`, `gen_time`, `tsr_sha256`); the tokens are at
  https://files.noteblock.kr/audit/tsa/<id>.tsr.
- `head.txt`: newest witnessed checkpoint.

Full checkpoints: https://files.noteblock.kr/audit/log/<YYYY-MM-DD>.jsonl. An evidence bundle (`.ztbundle.zip`) is
checked offline with its own `verify.py` (`--keys-sha256 <the SHA-256 above>`) or at https://noteblock.kr/verify.

## 한국어

noteblock.kr 마인크래프트 서버 감사 로그(mcvps-audit v1)의 독립된 공개 고정점입니다. 기록하는 서버마다 기록에
서명하고, 8GB VPS의 수집기가 1분마다 체크포인트를 만들고, 따로 떨어진 집의 증인 장치(rpi1)가 모든 체크포인트를
검증·연서명하고 FreeTSA RFC 3161 시각 증명을 받아 공개합니다. 이 저장소에는 공개 정보만 있습니다: 키 목록과 증인이
연서명한 모든 체크포인트의 해시. 플레이어 정보, IP, 기록 내용은 없습니다. audit-witness가 쓰고 `mirror_push.py`가
올립니다. 덧붙이기만 합니다: 이미 올린 줄은 고치지 않으므로(현재 값인 `keys.json`, `head.txt`, 이 README 제외) git
기록이 각 줄이 처음 공개된 때를 보여 줍니다.

- `keys.json`: 현재 키 목록, 일련번호 1, JCS 바이트의 SHA-256 `87c1f7b79701e0cbedd5e577551452c6e1b93fa8aa9656d85d40646a3fb8425c`; `keys/<sha256>.json`: 모든 이전 판.
- `checkpoints/<YYYY-MM-DD>.txt`: 증인이 연서명한 체크포인트마다 `<id> <hash>` 한 줄 (체크포인트의 UTC 날짜별).
- `tsa/index.jsonl`: FreeTSA 시각 증명 목록; 증명 파일은 https://files.noteblock.kr/audit/tsa/<id>.tsr.
- `head.txt`: 가장 최근에 증인이 확인한 체크포인트.

체크포인트 전체: https://files.noteblock.kr/audit/log/<YYYY-MM-DD>.jsonl. 증거 묶음(`.ztbundle.zip`)은 안에 든
`verify.py`(`--keys-sha256 <위 SHA-256>`)나 https://noteblock.kr/verify 에서 오프라인으로 검증합니다.
