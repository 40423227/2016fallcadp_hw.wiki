# 上課筆記

1.下載mini2016fall.7z工具

2.到mdecourse的2016fallCADP點擊fork

3.建立自己的作業倉儲，組長還須建立2016fallcadp_ag8倉儲

4.在倉儲建立gh-pages分支

5.將組別倉儲clone下來，切換到gh-pages分支

6.使用git submodule add -b gh-pages 指令將組員的作業倉儲加入子模組

7.每周定時使用

(1) git submodule init

(2)git submodule update和

(3)git submodule foreach "(git checkout gh-pages; git pull)&"來更新

8.設定shareX的儲存位置

(1)Application settings

(2)path選擇想儲存的位置即可

9.使用solvespace練習繪製零件