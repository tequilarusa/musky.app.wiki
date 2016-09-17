```typescript
class MyskuSdkFactory {
  createSdk() -> MyskuSdk
}


class MyskuSdk {
  /**
   * Передаёт в SDK авторизационные куки пользователя.
   * Мы получаем куки, когда пользователь авторизуется на сайте через наше приложение.
   */
  setAuth(cookies)
  
  //## Получение информации
  getArticle(articleId: Article.Id) -> Article
}

//## Статья
abstract class ArticleContent {
  // Образец данных в комментариях из этой статьи: http://mysku.ru/blog/china-stores/44562.html

  getId() -> Article.Id

  // Tenda AC6 роутер не оправдавший ожиданий 
  getTitle() -> String

  // Содержимое статьи (HTML). См. также https://developer.android.com/reference/android/text/Html.html#fromHtml(java.lang.String, int, android.text.Html.ImageGetter, android.text.Html.TagHandler) или http://www.hidroh.com/2016/02/27/richtext-textview-versus-webview/
  getContent() -> String

  // Магазины Китая, Aliexpress.com, Сетевое оборудование
  getBlogs() -> List<Blog>

  // $ 28.69
  getPrice() -> Double

  // https://ru.aliexpress.com/item/...
  getMarketLink() -> String

  // Tenda, Tenda AC6, Оборудование Wi-Fi и 3G
  getTags() -> List<Tag>

  // 11.09.2016 09:03
  getDate() -> Date

  // Автор: rozr
  getAuthorId() -> Author.Id

  // Количество просмотров: 4161
  getViewCount() -> Integer

  // Обзор понравился: +16
  getRating() -> Integer
}

class NormalArticleContent extends ArticleContent {
  // Пример: http://mysku.ru/blog/china-stores/44562.html

  // Планирую купить: +2
  getGoingToPurchase() -> Integer
}

class CouponArticleContent extends ArticleContent {
  // Пример: http://mysku.ru/blog/discounts/44566.html

  // HT17OFF10
  getCouponCode() -> String

  // 21.09.2016 или null, когда даты истечения нет
  getCouponExpirationDate() -> Date or null
}

class Comment {
  // Rich text
  getContent() -> String

  getDate() -> Date

  getAuthorId() -> Author.Id

  getAuthorName() -> 

  getRating() -> Integer

  getReplies() -> List<Comment>
}

class Blog {
  
}

class Category {

}

class Tag {

}

class Author {

}
```