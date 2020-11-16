# 見出し1

### やること

- [x] やること１
- [x] やること2

### おしゃれな見出し

https://codepen.io/laravelstudy-note/pen/XWKGMRE

### Laravelのよく使うコマンド

- php artisan serve
  - **サーバー**を起動する
- php artisan make:controller
  - **コントローラー**を作成する

[Google](https://www.google.co.jp/)

https://www.google.co.jp/

| TH1 | TH2 |
----|---- 
| TD1 | TD3 |
| TD2 | TD4 |


## あいうえおについて

### 序文

あああああ  
あああああああ

> 本日21:00〜よろしくおねがいします。  
> Zoomミーティングに参加する   
> https://us04web.zoom.us/j/71575598013?pwd=TWxENEMzbmhLa3hIbFE0RkZBSXFHQT09  
> ミーティングID: 715 7559 8013  
> パスコード: 0cXScq  

開発サーバーを起動するコマンド（``php artisan serve``）を実行します。

```
$ php artisan serve
$ php artisan make:migration
```

```
public function show(){

        $topContent = new TopContent();

        $user_list = $topContent->getRecommendUser();
        $skill_list = $topContent->getRecommendSkill();
        //dd($skill_list);
        //dd($user_list);

       return view('top',[
           "skill_list" => $skill_list,
           "user_list" => $user_list
       ]);
}
```



いいいい

## かきくけこについて

## さしすせそについて
