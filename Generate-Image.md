# MS Copilot

```
import openai
import base64
from PIL import Image
from io import BytesIO

# OpenAIのAPIキーを設定
openai.api_key = 'YOUR_API_KEY'

def generate_and_save_image(prompt, file_name):
    response = openai.Image.create(
        prompt=prompt,
        n=1,  # 生成する画像の数
        size='512x512',  # 画像のサイズ
        response_format='b64_json'
    )
    
    # 画像データを取得
    image_data = response['data'][0]['b64_json']
    
    # base64文字列を画像に変換
    image = Image.open(BytesIO(base64.b64decode(image_data)))
    
    # 画像を表示
    image.show()
    
    # 画像を保存
    image.save(file_name)

# プロンプトに基づいて画像を生成し、ファイルとして保存
generate_and_save_image('A fantasy landscape with mountains and a river', 'generated_image.png')
```

# Anthropic Claude

```
import os
from openai import OpenAI
import requests
from datetime import datetime

def generate_and_save_image(prompt, output_dir="generated_images"):
    # OpenAI clientの初期化
    client = OpenAI(api_key=os.getenv("OPENAI_API_KEY"))
    
    # 出力ディレクトリの作成
    os.makedirs(output_dir, exist_ok=True)
    
    try:
        # 画像生成リクエスト
        response = client.images.generate(
            model="dall-e-3",
            prompt=prompt,
            size="1024x1024",
            quality="standard",
            n=1
        )
        
        # 画像URLの取得
        image_url = response.data[0].url
        
        # 画像のダウンロード
        image_response = requests.get(image_url)
        
        # ファイル名の生成（タイムスタンプ付き）
        timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
        filename = f"{output_dir}/image_{timestamp}.png"
        
        # 画像の保存
        with open(filename, "wb") as f:
            f.write(image_response.content)
            
        print(f"画像を保存しました: {filename}")
        return filename
        
    except Exception as e:
        print(f"エラーが発生しました: {str(e)}")
        return None

if __name__ == "__main__":
    # API keyの設定
    os.environ["OPENAI_API_KEY"] = "your-api-key-here"
    
    # 画像生成
    prompt = "青い空と白い雲がある美しい風景"
    generate_and_save_image(prompt)
```