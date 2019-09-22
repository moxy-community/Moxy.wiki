Moxy is Android MVP helper library

![schemmatic_using](https://habrastorage.org/files/a2e/b51/8b4/a2eb518b465a4df9b47e68794519270d.gif)

What's happened here:

1. At _View_ happened action ![orange_triangle](https://habrastorage.org/files/169/dd8/235/169dd8235cd145c79512b2f15427f3df.png), that is passed to _Presenter_
1. _Presenter_ sends command ![orange_circle](https://habrastorage.org/files/32e/fb5/b55/32efb5b550a346c7b577757c5bfe5f7f.png) to _ViewState_
1. _ViewState_ adds a command ![orange_circle](https://habrastorage.org/files/32e/fb5/b55/32efb5b550a346c7b577757c5bfe5f7f.png) to commands queue, and then passes it to _View_
1. _View_ brings itself into a state specified in the command ![orange_circle](https://habrastorage.org/files/32e/fb5/b55/32efb5b550a346c7b577757c5bfe5f7f.png)
1. _Presenter_ starts async request ![green square](https://habrastorage.org/files/67e/f93/f6e/67ef93f6ece84cab94485a032c10d9cd.png) to _Model_
1. _Presenter_ receives result of request ![green square](https://habrastorage.org/files/67e/f93/f6e/67ef93f6ece84cab94485a032c10d9cd.png) from _Model_
1. _Presenter_ sends command ![red_circle](https://habrastorage.org/files/91e/beb/65c/91ebeb65c4d9493c8c20e11e97ef34ed.png) to _ViewState_
1. _ViewState_ adds a command ![red_circle](https://habrastorage.org/files/91e/beb/65c/91ebeb65c4d9493c8c20e11e97ef34ed.png) to commands queue, remove existing command ![orange_circle](https://habrastorage.org/files/32e/fb5/b55/32efb5b550a346c7b577757c5bfe5f7f.png) and then passes it to _View_
1. _View_ brings itself into a state specified in the command ![red_circle](https://habrastorage.org/files/91e/beb/65c/91ebeb65c4d9493c8c20e11e97ef34ed.png)
1. _Presenter_ sends command ![green_circle](https://habrastorage.org/files/9f6/1c6/dc2/9f61c6dc2ef54449855d2011bd5b8386.png) to _ViewState_
1. _ViewState_ adds a command ![green_circle](https://habrastorage.org/files/9f6/1c6/dc2/9f61c6dc2ef54449855d2011bd5b8386.png) to commands queue and then passes it to _View_
1. _View_ brings itself into a state specified in the command ![green_circle](https://habrastorage.org/files/9f6/1c6/dc2/9f61c6dc2ef54449855d2011bd5b8386.png)
1. New/recreated _View_ attach to existing _Presenter_
1. _ViewState_ sends queue of saved commands to new/recreate _View_
1. New/recreated _View_ brings itself into a state specified in the commands ![red_circle](https://habrastorage.org/files/91e/beb/65c/91ebeb65c4d9493c8c20e11e97ef34ed.png) and ![green_circle](https://habrastorage.org/files/9f6/1c6/dc2/9f61c6dc2ef54449855d2011bd5b8386.png)

# [References](https://github.com/moxy-community/Moxy/wiki/Articles-and-video)