# Chat Template Test

OpenAI Chat 메시지를 chat template으로 변환하는 테스트입니다.

## 실행 방법

```bash
python3 ./test_chat_template.py
```

## 테스트 케이스

- Case 1: Image + Text → Text
- Case 2: Audio → Audio
- Case 2.1.2: Text + Audio → Audio
- Case 3: Image + Text → Image + Text (with tools)
- Case 5: Video + Audio → Audio
- Multi-turn conversation
