컴포넌트 단위 구조.

index
  sidebar(#sidebar) => 모든 레이아웃에서 동일하게 사용. 이후 생략
    search(#search)
    category_menu(#menu)
    bookmark_menu(#menu)
    get_in_touch(section)
  main
    Header(#header)
      icons(.icons)
    banner(#banner)
    notice(section)
      header(header)
      more(a)
      list(table)
    recently_post_list
      header
      list(article)
    