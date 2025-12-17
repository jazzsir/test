# Chat Template Test (Track A - Image Only)

Chat 메시지를 chat template으로 변환하는 테스트입니다.
Track A는 이미지 처리만 지원합니다.

## 실행 방법

```bash
cd omni_chainer/tests/chat_template/track_a
python3 ./test_chat_template.py
```

## 테스트 케이스

- Case 1: Image + Text → Text
- Case 5: Video + Text → Text
- Multi-turn conversation

## Track A vs Track B

- Track A: 이미지/비디오 입력만 가능 (멀티모달 출력 불가)
- Track B: 이미지, 오디오, 비디오 입력/출력 모두 처리 가능
- 두 트랙 모두 OpenAI Chat Completion API 표준 형식을 사용합니다.
