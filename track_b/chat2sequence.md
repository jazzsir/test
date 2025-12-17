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
            "url": "s3://hcx-image/..."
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
<|mime_start|>{"id": "image_00", "type": "image/png", "filename": "image.png"}<|mime_end|>
<|discrete_image_start|><|DISCRETE_IMAGE_PAD|><|discrete_image_end|>
<|image_start|><|IMAGE_PAD|><|image_end|>
이 표정 어때?<|im_end|>
<|im_start|>assistant
<think>

</think>

웃음이 맑고 좋네요.<|im_end|>
```


## Case 2: Input: Audio, Output: Audio

### Request 1
#### OpenAI Chat Request
```json
{
  "model": "gpt-4o-audio-preview",
  "messages": [
    {
      "role": "system",
      "content": "System Prompt"
    },
    {
      "role": "user",
      "content": [
        {
          "type": "input_audio",
          "input_audio": {
            "data": "<base64_encoded(s3://hcx-audio/....wav)>",
            "format": "wav"
          }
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
<|mime_start|>{"id": "audio_00", "type": "audio/mpeg", "filename": "user_query.wav"}<|mime_end|>
<|audio_aux_start|>다음 중 audio_duration은 오디오 길이 정보입니다. 참고하여 답변하세요. {"audio_duration": "3.50s"}<|audio_aux_end|>
<|discrete_audio_start|><|DISCRETE_AUDIO_PAD|><|discrete_audio_end|>
<|audio_start|><|AUDIO_PAD|><|audio_end|><|im_end|>
<|im_start|>assistant
<think>

</think>

<user_transcript>이 사람이 서 있는 장면을 한국어로 묘사해봐.</user_transcript>
<assistant_transcript>이미지 속 사람은 산 정상에 서 있습니다. 그는 오렌지색 재킷과 검은 모자를 착용하고 있으며, 주위를 둘러싼 눈 덮인 산맥과 맑은 하늘을 배경으로 하고 있습니다. 사람의 뒤쪽으로는 웅장한 산들이 연속적으로 이어져 있고, 산 아래쪽에는 파란 호수나 강이 펼쳐져 있습니다. 해가 지거나 뜨는 것처럼 보이는 시간대에 찍힌 것으로, 하늘은 남색과 주황색이 어우러져 황혼이나 새벽의 빛을 띠고 있으며, 사람이 서 있는 자리는 눈이 덮이지 않은 언덕 부분입니다. 전체적으로 고요하고 평화로운 자연의 아름다움이 느껴지는 장면입니다.</assistant_transcript>
<audio_decoder_call>
<speaker_info>{"speaker": "mltm", "gender": "male", "emotion": "neutral"}</speaker_info>
<discrete_audio><|DISCRETE_AUDIO_PAD|></discrete_audio>
</audio_decoder_call><|im_end|>
```

## Case 2.1.1: Input: Text, Output: Audio

### Request 1
#### OpenAI Chat Request
```json
{
  "model": "gpt-4o-audio-preview",
  "messages": [
    {
      "role": "system",
      "content": "System Prompt"
    },
    {
      "role": "user",
      "content": "입력 텍스트를 40대 여성의 슬픈 말투로 말해줘.\n벌레를 갖다 주었다고 우쭐대다니, 참 이상해."
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "t2i_model_generation",
        "description": "Generates an RGB image based on the provided discrete image representation.",
        "parameters": {
          "type": "object",
          "required": ["discrete_image_token"],
          "properties": {
            "discrete_image_token": {
              "type": "string",
              "description": "A serialized string of discrete vision tokens, encapsulated by special tokens. The format must be strictly followed: <|discrete_image_start|><|vision_ratio_4:3|><|vision_token|><|visionaaaaa|><|visionbbbbb|>... <|visionzzzzz|><|vision_eol|><|vision_eof|><|discrete_image_end|>.",
              "minLength": 1
            }
          }
        }
      }
    }
  ]
}
```

#### Processed Sequence
```
```
## Case 2.1.2: Input: Text + Audio, Output: Audio

### Request 1
#### OpenAI Chat Request
```json
{
  "model": "gpt-4o-audio-preview",
  "messages": [
    {
      "role": "system",
      "content": "System Prompt"
    },
    {
      "role": "user",
      "content": [
        {
          "type": "text",
          "text": "입력 음성을 40대 여성의 슬픈 말투로 바꿔줘."
        },
        {
          "type": "input_audio",
          "input_audio": {
            "data": "<base64_encoded(s3://hcx-audio/folder1/original.wav)>",
            "format": "wav"
          }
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
입력 음성을 40대 여성의 슬픈 말투로 바꿔줘.
<|mime_start|>{"id": "audio_00", "type": "audio/mpeg", "filename": "user_query.wav"}<|mime_end|>
<|audio_aux_start|>다음 중 audio_duration은 오디오 길이 정보입니다. 참고하여 답변하세요. {"audio_duration": "<|audio_meta_duration|>"}<|audio_aux_end|>
<|discrete_audio_start|><|DISCRETE_AUDIO_PAD|><|discrete_audio_end|>
<|audio_start|><|AUDIO_PAD|><|audio_end|><|im_end|>
<|im_start|>assistant
<think>

</think>

<user_transcript>벌레를 갖다 주었다고 우쭐대다니, 참 이상해.</user_transcript>
<assistant_transcript>벌레를 갖다 주었다고 우쭐대다니, 참 이상해.</assistant_transcript>
<audio_decoder_call>
<speaker_info>{"gender": "f", "age": "40-50", "emotion": "sad"}</speaker_info>
<discrete_audio><|DISCRETE_AUDIO_PAD|></discrete_audio>
</audio_decoder_call><|im_end|>
```
## Case 2.1.3: Input: Audio + Audio, Output: Audio

### Request 1
#### OpenAI Chat Request
```json
{
  "model": "gpt-4o-audio-preview",
  "messages": [
    {
      "role": "system",
      "content": "System Prompt"
    },
    {
      "role": "user",
      "content": [
        {
          "type": "input_audio",
          "input_audio": {
            "data": "<base64_encoded(s3://hcx-audio/folder1/prompt.wav)>",
            "format": "wav"
          }
        },
        {
          "type": "input_audio",
          "input_audio": {
            "data": "<base64_encoded(s3://hcx-audio/folder1/original.wav)>",
            "format": "wav"
          }
        }
      ]
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "t2i_model_generation",
        "description": "Generates an RGB image based on the provided discrete image representation.",
        "parameters": {
          "type": "object",
          "required": ["discrete_image_token"],
          "properties": {
            "discrete_image_token": {
              "type": "string",
              "description": "A serialized string of discrete vision tokens, encapsulated by special tokens. The format must be strictly followed: <|discrete_image_start|><|vision_ratio_4:3|><|vision_token|><|visionaaaaa|><|visionbbbbb|>... <|visionzzzzz|><|vision_eol|><|vision_eof|><|discrete_image_end|>.",
              "minLength": 1
            }
          }
        }
      }
    }
  ]
}
```

#### Processed Sequence
```
```
## Case 3: Input: Image + Text, Output: Image + Text

### Request 1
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
          "type": "text",
          "text": "내 그림을 더 개선해 주고, 설명해봐."
        },
        {
          "type": "image_url",
          "image_url": {
            "url": "s3://hcx-image/folder7/1.png"
          }
        }
      ]
    }
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "t2i_model_generation",
        "description": "Generates an RGB image based on the provided discrete image representation.",
        "parameters": {
          "type": "object",
          "required": ["discrete_image_token"],
          "properties": {
            "discrete_image_token": {
              "type": "string",
              "description": "A serialized string of discrete vision tokens, encapsulated by special tokens. The format must be strictly followed: <|discrete_image_start|><|vision_ratio_4:3|><|vision_token|><|visionaaaaa|><|visionbbbbb|>... <|visionzzzzz|><|vision_eol|><|vision_eof|><|discrete_image_end|>.",
              "minLength": 1
            }
          }
        }
      }
    }
  ]
}
```

#### Processed Sequence
```
<|im_start|>system
# Tools

You may call one or more functions to assist with the user query.

You are provided with function signatures within <tools></tools> XML tags:
<tools>
{"function": {"name": "t2i_model_generation", "description": "Generates an RGB image based on the provided discrete image representation.", "parameters": {"type": "object", "required": ["discrete_image_token"], "properties": {"discrete_image_token": {"type": "string", "description": "A serialized string of discrete vision tokens, encapsulated by special tokens. The format must be strictly followed: <|discrete_image_start|><|vision_ratio_4:3|><|vision_token|><|visionaaaaa|><|visionbbbbb|>... <|visionzzzzz|><|vision_eol|><|vision_eof|><|discrete_image_end|>.", "minLength": 1}}}}}
</tools>

For each function call, output the function name and arguments within the following XML format:
<tool_call>{function-name}
<arg_key>{arg-key-1}</arg_key>
<arg_value>{arg-value-1}</arg_value>
<arg_key>{arg-key-2}</arg_key>
<arg_value>{arg-value-2}</arg_value>
...
</tool_call><|im_end|>
<|im_start|>user
내 그림을 더 개선해 주고, 설명해봐.
<|mime_start|>{"id": "image_00", "type": "image/jpeg", "filename": "....jpg"}<|mime_end|>
<|discrete_image_start|><|DISCRETE_IMAGE_PAD|><|discrete_image_end|>
<|image_start|><|IMAGE_PAD|><|image_end|><|im_end|>
<|im_start|>assistant
<think>

</think>

네 우선 그림을 그려드릴게요.
<tool_call>t2i_model_generation
<arg_key>discrete_image_token</arg_key>
<arg_value>
<|discrete_image_start|><|DISCRETE_IMAGE_PAD|><|discrete_image_end|>
</arg_value>
</tool_call><|im_end|>
<|im_start|>tool
<tool_response>t2i_model_generation
{"type": "image/jpeg", "fileurl": "images/1488affd1f0d4f289d22de2a86674d93.zip#00000164.03.00.png"}
</tool_response><|im_end|>
<|im_start|>assistant
<|mime_start|>{"id": "image_01", "type": "image/png", "filename": "images/1488affd1f0d4f289d22de2a86674d93.zip#00000164.03.00.png"}<|mime_end|>
<|discrete_image_start|><|DISCRETE_IMAGE_PAD|><|discrete_image_end|>
<|image_start|><|IMAGE_PAD|><|image_end|>
이제, 의도를 설명해 드릴게요. 의도는 ... 입니다.<|im_end|>
```

## Case 4: Input: Image + Audio, Output: Audio

### Request 1
#### OpenAI Chat Request
```json
{
  "model": "gpt-4o-audio-preview",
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
            "url": "s3://hcx-image/..."
          }
        },
        {
          "type": "input_audio",
          "input_audio": {
            "data": "<base64_encoded(s3://hcx-audio/....wav)>",
            "format": "wav"
          }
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
<|mime_start|>{"id": "image_00", "type": "image/png", "filename": "image.png"}<|mime_end|>
<|discrete_image_start|><|DISCRETE_IMAGE_PAD|><|discrete_image_end|>
<|image_start|><|IMAGE_PAD|><|image_end|>
<|mime_start|>{"id": "audio_00", "type": "audio/mpeg", "filename": "user_query.wav"}<|mime_end|>
<|audio_aux_start|>다음 중 audio_duration은 오디오 길이 정보입니다. 참고하여 답변하세요. {"audio_duration": "<|audio_meta_duration|>"}<|audio_aux_end|>
<|discrete_audio_start|><|DISCRETE_AUDIO_PAD|><|discrete_audio_end|>
<|audio_start|><|AUDIO_PAD|><|audio_end|><|im_end|>
<|im_start|>assistant
<think>

</think>

<user_transcript>이 차트 분석해줘.</user_transcript>
<assistant_transcript>해당 차트 내용을 설명 드릴게요 ... 와 같습니다.</assistant_transcript>
<audio_decoder_call>
<speaker_info>{"speaker": "mltm", "gender": "male", "emotion": "neutral"}</speaker_info>
<discrete_audio><|DISCRETE_AUDIO_PAD|></discrete_audio>
</audio_decoder_call><|im_end|>
```

## Case 5: Input: Video + Audio, Output: Audio

### Request 1
#### OpenAI Chat Request
```json
{
  "model": "gpt-4o-video-audio-preview",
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
          "type": "input_audio",
          "input_audio": {
            "data": "<base64_encoded(s3://hcx-audio/squassation.flac)>",
            "format": "flac"
          }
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
<|video_aux_start|>다음 중 video_duration은 비디오 길이 정보입니다. 참고하여 답변하세요. {"video_duration": "26.46s"}<|video_aux_end|>
<|video_start|><|VIDEO_PAD|><|VIDEO_PAD|><|VIDEO_PAD|><|VIDEO_PAD|><|VIDEO_PAD|><|VIDEO_PAD|>... (<|VIDEO_PAD|><|VIDEO_AUDIO_PAD|>가 섞인 sequence) ...<|VIDEO_PAD|><|VIDEO_AUDIO_PAD|><|video_end|>
<|mime_start|>{"id": "audio_00", "type": "audio/flac", "filename": "squassation.flac"}<|mime_end|>
<|audio_aux_start|>다음 중 audio_duration은 오디오 길이 정보입니다. 참고하여 답변하세요. {"audio_duration": "2.22s"}<|audio_aux_end|>
<|discrete_audio_start|><|DISCRETE_AUDIO_PAD|><|DISCRETE_AUDIO_PAD|>...<|DISCRETE_AUDIO_PAD|><|DISCRETE_AUDIO_PAD|><|discrete_audio_end|>
<|audio_start|><|AUDIO_PAD|>...<|AUDIO_PAD|><|audio_end|><|im_end|>
<|im_start|>assistant
<think>

</think>

<user_transcript>영상의 배경은 무엇인가요?</user_transcript>
<assistant_transcript>영상의 배경은 집 내부로, 정리되지 않은 화장품이 널브러진 상태의 공간입니다.</assistant_transcript>
<audio_decoder_call>
<speaker_info></speaker_info>
<discrete_audio>
<|discrete_audio_start|><|DISCRETE_AUDIO_PAD|><|DISCRETE_AUDIO_PAD|>...<|discrete_audio_end|>
</discrete_audio>
</audio_decoder_call><|im_end|>
```
