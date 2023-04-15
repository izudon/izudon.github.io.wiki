# 結論

* 単数系と複数形を変換するには ``String`` の ``.pluralize`` ``.singularize`` を用いる。
* 不規則変化は ``config/initializers/inflections.rb`` に登録しておける。
* 登録されていない不規則変化では変換ミスもしばしば起こる。  
  ``tooth`` -> ``tooths`` / ``chaches`` -> ``cach`` など。

# 不規則変化登録の例

```ruby
ActiveSupport::Inflector.inflections(:en) do |inflect|
  inflect.irregular 'uta', 'uta'
  #   inflect.plural /^(ox)$/i, '\1en'
  #   inflect.singular /^(ox)en/i, '\1'
  #   inflect.irregular 'person', 'people'
  #   inflect.uncountable %w( fish sheep )
end
```

# 資料

* [Rails6 のちょい足しな新機能を試す19（model の単数形と複数形変換警告編） - Qiita](https://qiita.com/suketa/items/82da66f61c9a0f337126)
* [[Ruby on Rails] 単数系と複数形でハマった時の解決方法](https://zenn.dev/ivry/articles/6d834e35a73f22)
* [Railsで単語の単数・複数変換を制御する - blog.beaglesoft.net](https://blog.beaglesoft.net/entry/2017/04/08/133441)
