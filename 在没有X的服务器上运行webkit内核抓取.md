xvfb-run 是一个用于在没有x环境下虚拟x环境进行一些渲染的工具

如果你是ubuntu系统，可以简单使用

    sudo apt-get install xvfb-run

    xvfb-run python demowebkit.py

CentOS系列也有替代的

    ============================== N/S Matched: xvfb ===============================
    xorg-x11-server-Xvfb.i686 : A X Windows System virtual framebuffer X server.

使用它就可以进行[webkit内核方式](https://github.com/princehaku/pyrailgun/wiki/%E4%BD%BF%E7%94%A8webkit%E5%86%85%E6%A0%B8%E6%8A%93%E5%8F%96%E7%BD%91%E9%A1%B5)的抓取了

