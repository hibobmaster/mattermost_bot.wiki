Image Generation with [DALL·E](https://platform.openai.com/docs/api-reference/images/create) or [LocalAI](https://localai.io/features/image-generation/) or [stable-diffusion-webui](https://github.com/AUTOMATIC1111/stable-diffusion-webui/wiki/API)

sample `.env`
```env
SERVER_URL="xxxxx.xxxxxx.xxxxxxxxx"
EMAIL="xxxxxx"
USERNAME="@chatgpt"
PASSWORD="xxxxxxxxxxxxxx"
IMAGE_GENERATION_ENDPOINT="http://127.0.0.1:7860/sdapi/v1/txt2img"
IMAGE_GENERATION_BACKEND="sdwui" # openai or sdwui or localai
```

sample `config.json`
```json
{
    "server_url": "xxxx.xxxx.xxxxx",
    "email": "xxxx@xxxxx.xxxx",
    "username": "@chatgpt",
    "password": "xxxxxxx",
    "image_generation_endpoint": "http://localhost:8080/v1/images/generations",
    "image_generation_backend": "localai",
}
```
