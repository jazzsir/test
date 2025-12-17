## Case 1: Input: Image + Text, Output: Text

### Request
#### OpenAI Chat Request
```json
{
  "model": "gpt-4o",
  "messages": [
    {
      "role": "system",
      "content": "System Prompt"
    },
    {
      "role": "user",
      "content": [
        {
          "type": "image_url",
          "image_url": {
            "url": "s3://hcx-image/test_image.jpg"
          }
        },
        {
          "type": "text",
          "text": "이 표정 어때?"
        } 
      ]
    }
  ]
}
```

#### Processed Sequence
```
<|im_start|>system
<|im_end|>
<|im_start|>user
<|mime_start|>{"id": "image_00", "type": "image/jpeg", "filename": "test_image.jpg"}<|mime_end|>
<|image_start|><|IMAGE_PAD|><|image_end|>
이 표정 어때?<|im_end|>
<|im_start|>assistant
<think>

</think>

웃음이 맑고 좋네요.<|im_end|>
```

## Case 5: Input: Video + Text, Output: Text

참고: 비디오도 `type: "image_url"`을 사용하며, URL의 파일 확장자(`.mp4`, `.avi`, `.mov` 등)로 비디오 여부를 판단합니다.

### Request
#### OpenAI Chat Request
```json
{
  "model": "gpt-4o",
  "messages": [
    {
      "role": "system",
      "content": "System Prompt"
    },
    {
      "role": "user",
      "content": [
        {
          "type": "image_url",
          "image_url": {
            "url": "s3://hcx-video/filt.mp4"
          }
        },
        {
          "type": "text",
          "text": "영상의 배경은 무엇인가요?"
        }
      ]
    }
  ]
}
```

#### Processed Sequence
```
<|im_start|>system
<|im_end|>
<|im_start|>user
<|mime_start|>{"id": "video_00", "type": "video/mp4", "filename": "filt.mp4"}<|mime_end|>
<|video_aux_start|>다음 중 video_duration은 비디오 길이 정보입니다. 참고하여 답변하세요. {"video_duration": "<|video_meta_duration|>"}<|video_aux_end|>
<|video_start|><|VIDEO_PAD|><|video_end|>
영상의 배경은 무엇인가요?<|im_end|>
<|im_start|>assistant
<think>

</think>

영상의 배경은 집 내부로, 정리되지 않은 화장품이 널브러진 상태의 공간입니다.<|im_end|>
```

## Multi-turn Conversation

### Request
#### OpenAI Chat Request
```json
{
  "model": "gpt-4o",
  "messages": [
    {
      "role": "system",
      "content": "System Prompt"
    },
    {
      "role": "user",
      "content": [
        {
          "type": "image_url",
          "image_url": {
            "url": "s3://hcx-image/test_image.jpg"
          }
        },
        {
          "type": "text",
          "text": "이 표정 어때?"
        }
      ]
    },
    {
      "role": "assistant",
      "content": "웃음이 맑고 좋네요."
    },
    {
      "role": "user",
      "content": "더 자세히 설명해줘."
    }
  ]
}
```

#### Processed Sequence
```
<|im_start|>system
<|im_end|>
<|im_start|>user
<|mime_start|>{"id": "image_00", "type": "image/jpeg", "filename": "test_image.jpg"}<|mime_end|>
<|image_start|><|IMAGE_PAD|><|image_end|>
이 표정 어때?<|im_end|>
<|im_start|>assistant
웃음이 맑고 좋네요.<|im_end|>
<|im_start|>user
더 자세히 설명해줘.<|im_end|>
<|im_start|>assistant
<think>

</think>

```
