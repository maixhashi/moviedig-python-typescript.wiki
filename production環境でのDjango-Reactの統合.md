4. 本番環境での統合
ReactをビルドしてDjangoで提供
``` bash
cd frontend
npm run build
Reactのビルド出力（frontend/build）をDjangoの静的ファイルフォルダとして提供します。
```

settings.py の設定
``` python
import os

STATICFILES_DIRS = [os.path.join(BASE_DIR, '../frontend/build/static')]
STATIC_URL = '/static/'
```

urls.py にReactのindex.htmlを提供する設定
``` python
from django.views.generic import TemplateView

urlpatterns += [
    path('', TemplateView.as_view(template_name='index.html')),
]
```

ReactのビルドファイルをDjangoテンプレートディレクトリにコピー
``` bash
cp -r frontend/build/* backend/templates/
```

ポイント
 - 開発時はDjangoとReactのサーバーを個別に起動して、ReactがDjangoのAPIを呼び出します。
 - 本番環境ではReactのビルド出力をDjangoの静的ファイルとして提供し、統一されたアプリとしてデプロイします。
