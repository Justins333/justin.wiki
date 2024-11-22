import requests
from bs4 import BeautifulSoup
import time

def fetch_webpage(url):
    headers = {
        'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/95.0.4638.54 Safari/537.36'
    }
    try:
        response = requests.get(url, headers=headers, timeout=10)
        response.raise_for_status()  
        return response.text
    except requests.exceptions.RequestException as e:
        print(f"请求失败：{e}")
        return None

def parse_html(html_content):
    soup = BeautifulSoup(html_content, 'html.parser')
    # 根据实际情况修改标签和类名
    titles = soup.find_all('h2', class_='title')
    return [title.get_text().strip() for title in titles]

def save_to_file(data, filename):
    try:
        with open(filename, 'w', encoding='utf-8') as f:
            for item in data:
                f.write(item + '\n')
        print(f"数据已保存到 {filename}")
    except IOError as e:
        print(f"文件写入失败：{e}")

def main():
    url = 'https://example.com'  
    html_content = fetch_webpage(url)
    if html_content:
        data = parse_html(html_content)
        if data:
            save_to_file(data, 'titles.txt')
        else:
            print("未找到任何数据。")
    else:
        print("无法获取网页内容。")

if __name__ == '__main__':
    main()

