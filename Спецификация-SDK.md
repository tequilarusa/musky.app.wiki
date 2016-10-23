```typescript
class MyskuSdkFactory {
  createSdk(): MyskuSdk
}


class MyskuSdk {
  /**
   * Передаёт в SDK авторизационные куки пользователя.
   * Мы получаем куки, когда пользователь авторизуется на сайте через наше приложение.
   */
  setAuth(cookies)
  
  //## Получение информации
  articles {
    getRatedArticles(page: int = 0, callback: MyskuCallback<List<ArticlePreview>>)
    getRecentArticles(page: int = 0, callback: MyskuCallback<List<ArticlePreview>>)
    getTopArticles(page: int = 0, interval: TopArticlesInterval = TopArticlesInterval.WEEK, callback: MyskuCallback<List<ArticlePreview>>)

    getArticlesByCategory(categoryId: Category.Id, callback: MyskuCallback<List<ArticlePreview>>)
    getArticlesByTag(tagId: Tag.Id, callback: MyskuCallback<List<ArticlePreview>>)

    getArticlesCreatedByUser(userId: User.Id, callback: MyskuCallback<List<ArticlePreview>>)
    getArticlesFavoritedByUser(userId: User.Id, callback: MyskuCallback<List<ArticlePreview>>)

    // http://mysku.ru/search/topics/?q=%query%
    searchArticles(searchQuery: string, callback: MyskuCallback<List<ArticlePreview>>)
  }

  article {
    getFullArticle(articleId: ArticleContent.Id, callback: MyskuCallback<FullArticle>)
    addComment(articleId: ArticleContent.Id, body: String, replyTo: Comment.Id, callback: MyskuCallback<Comment>)
  }

  user {
    getUserComments(userId: User.Id, callback: MyskuCallback<List<Comment>>)
    getUserRating(userId: User.Id, interval: UserRatingInterval = UserRatingInterval.THIS_MONTH, callback: MyskuCallback<String>)
    increaseUserKarma(userId: User.Id, callback: MyskuCallback<User>)
    decreaseUserKarma(userId: User.Id, callback: MyskuCallback<User>)
    addFriend(userId: User.Id, callback: MyskuCallback<User>)
  }

  // TODO:  
  messaging {
    sendMessageToUser(userId: User.Id, header: String, body: String, callback: MyskuCallback<???>)
  }

  comment {
    increaseCommentRating(commentId: Comment.Id, callback: MyskuCallback<Comment>)
    decreaseCommentRating(commentId: Comment.Id, callback: MyskuCallback<Comment>)
  }

  other {
    getWebsiteRules(callback: MyskuCallback<String>)
  }

  enum TopArticlesInterval {
    DAY,
    WEEK,
    MONTH,
    ALL_TIME
  }

  enum UserRatingInterval {
    THIS_MONTH,
    PREVIOUS_MONTH
  }
}

interface MyskuCallback<T> {
  onSuccess(result: T)
  onError(error: MyskuError)
}

// TODO: проработать API детальнее
class MyskuError {

}


//## Полноценная статья на отдельной странице, например, как здесь: http://mysku.ru/blog/aliexpress/44787.html
class FullArticle {
  getContent(): ArticleContent

  getComments(): List<Comment>
}

//## Превью статьи, например, в списке статей 
class ArticlePreview {
  getContent(): ArticleContent

  getCommentCount(): String
}


//## Статья
abstract class ArticleContent {
  // Образец данных в комментариях из этой статьи: http://mysku.ru/blog/china-stores/44562.html

  getId(): ArticleContent.Id

  // Tenda AC6 роутер не оправдавший ожиданий 
  getTitle(): String

  // Содержимое статьи (HTML). См. также https://developer.android.com/reference/android/text/Html.html#fromHtml(java.lang.String, int, android.text.Html.ImageGetter, android.text.Html.TagHandler) или http://www.hidroh.com/2016/02/27/richtext-textview-versus-webview/
  getBody(): String

  // Магазины Китая, Aliexpress.com, Сетевое оборудование
  getCategories(): List<Category>

  // $ 28.69
  getPrice(): String

  // https://ru.aliexpress.com/item/...
  getMarketLink(): String

  // Tenda, Tenda AC6, Оборудование Wi-Fi и 3G
  getTags(): List<Tag>

  // Обзор понравился: +16
  getRating(): String

  getDate(): String
  getAuthor(): User
  getViewCount(): String
}

class NormalArticleContent extends ArticleContent {
  // Пример: http://mysku.ru/blog/china-stores/44562.html

  // Планирую купить: +2
  getGoingToPurchase(): String
}

class CouponArticleContent extends ArticleContent {
  // Пример: http://mysku.ru/blog/discounts/44566.html

  // HT17OFF10
  getCouponCode(): String

  // 21.09.2016 или null, когда даты истечения нет
  getCouponExpirationDate(): String
}


//## Комментарий
class Comment {
  // HTML
  getId(): Comment.Id

  getBody(): String

  getDate(): String

  getAuthorId(): User.Id

  getAuthorName(): String

  // Ссылка на маленькое фото профиля автора
  getAuthorThumbnail(): String  

  getRating(): String

  getReplies(): List<Comment>
}

class Category {
  getId(): Category.Id

  getKind(): Category.Kind

  getName(): String

  enum Kind {
    BLOG,
    CATALOG,
    STORE
  }
}

class Tag {
  getId(): Tag.Id

  getName(): String
}

class User {
  // http://mysku.ru/profile/katya_rus/

  getId(): User.Id

  // katya_rus
  getUsername(): String 
}

class UserDetails {
  // http://mysku.ru/profile/katya_rus/

  getId(): User.Id

  // katya_rus
  getUsername(): String

  // Серый katya_rus
  getRealName(): String

  // Пол: женский, Местоположение: ..., О себе: ..., проч.
  getPersonalData(): Map<String, String> 

  getFriends(): List<User>

  getSubscriptions(): List<User>

  getAutodetectedCountry(): String

  getRegistered(): String

  getLastVisit(): String

  getKarma(): String

  getKarmaVoteCount(): String 
}
```