实验三.SIFT 特征匹配

一、实验目的
1.掌握图像拼接的基本原理与完整流程，理解如何把两张有重叠区域的图片拼成一张全景图；
2.学会使用 OpenCV 的 SIFT 特征检测算法提取图像关键点与描述符；
3.理解 FLANN 特征匹配与 Lowe 比率测试筛选优质匹配点的方法；
4.理解单应矩阵（Homography）的物理意义，掌握用 RANSAC 稳健估计单应矩阵的方法；
5.掌握通过透视变换（warpPerspective）和平移把图像投影到同一坐标系实现拼接的完整实现，并能用 Python 独立完成。

二、实验过程

1.环境准备： SIFT 算法被放置在 OpenCV 扩展模块中，因此需要安装`opencv‑contrib‑python`以及数值计算库`numpy`，普通`opencv‑python`不提供 SIFT 接口。同时准备两张存在**足够重叠区域**的图片`a.jpg`、`b.jpg`，两张图片为同一平面场景的不同视角拍摄；若重叠占比过小，能够提取的有效匹配点不足，会直接导致拼接失败。。
<img width="1112" height="632" alt="image" src="https://github.com/user-attachments/assets/1a786aa4-4f6b-4a29-ac0d-f1bf8d2f7008" />

2.读取与灰度化：使用`cv2.imread()`读取 a、b 两张彩色图像。SIFT 特征检测算法仅接收灰度图像作为输入，调用`cv2.cvtColor()`，将 BGR 格式的彩色图像转换为灰度图像。灰度图像舍弃色彩通道，减少数据维度，降低后续特征提取的计算开销
<img width="1096" height="288" alt="image" src="https://github.com/user-attachments/assets/13150e7e-e825-4b7a-9e65-7a46ca8f95dd" />

3.特征提取：用 sift.detectAndCompute 提取两图各自的关键点和描述符；
<img width="784" height="318" alt="image" src="https://github.com/user-attachments/assets/5ef716f5-7c32-483d-83d4-00bc72ec6610" />

4.特征匹配：用 FlannBasedMatcher.knnMatch 每个点找 2 个最近邻；
<img width="940" height="264" alt="image" src="https://github.com/user-attachments/assets/dc276668-a520-491c-9535-2b56c09266a5" />

5.筛选匹配：用 Lowe 比率测试（m.distance < 0.7 * n.distance）保留区分度高、可信的匹配点，去掉误匹配；
<img width="1126" height="366" alt="image" src="https://github.com/user-attachments/assets/79675513-b6b3-4098-9644-e76b3febaaab" />

6.求单应矩阵：用 findHomography(..., RANSAC, 5.0) 从匹配点对中稳健地拟合两图间的变换关系 H；
<img width="1126" height="348" alt="image" src="https://github.com/user-attachments/assets/b8f0794d-1c15-464b-b667-defe292557ec" />

7.透视变换拼接：把 b 图四个角点按 H 变换，计算拼接画布尺寸，加平移矩阵避免负坐标，用 warpPerspective 把 b 图变换到 a 图坐标系；
<img width="1080" height="910" alt="image" src="https://github.com/user-attachments/assets/a05aefd9-92f6-4848-9476-ab8c58f3b749" />

8.融合与输出：把 a 图贴到对应位置，imshow 显示匹配点和拼接结果，imwrite 保存 stitched_result.jpg。
<img width="1146" height="622" alt="image" src="https://github.com/user-attachments/assets/a33ed94c-f954-4de2-a985-ec7ebf228d09" />

三、运行结果
运行成功，弹出匹配点可视化窗口和拼接结果窗口，两张重叠图片被正确拼接成一张完整全景图并保存。
<img width="1104" height="642" alt="image" src="https://github.com/user-attachments/assets/54441a6c-edcd-4b46-a795-73154565330b" />
<img width="1120" height="614" alt="image" src="https://github.com/user-attachments/assets/5c4192f7-a65d-4880-b077-c8f7cc551910" />

实验中遇到的问题及解决方式
1. 拼接结果窗口尺寸过大：透视变换生成的全景画布分辨率很高，尺寸超过显示器屏幕大小，OpenCV 弹出的显示窗口占满屏幕，无法完整查看整张拼接图片，窗口操作卡顿。
解决方法：只针对显示图像做缩放处理，使用`cv2.resize()`按比例缩小拼接图像用于`imshow`预览；保存文件依旧使用原始未缩放的画布，保证输出图片的原始分辨率不受修改。

2. 拼接结果严重扭曲变形：有效匹配点数量不足，Lowe 比率阈值设置过大，混入大量误匹配，造成`findHomography`求解得到错误的单应矩阵。
解决：适当降低 Lowe 比率阈值提高筛选严格程度，或者更换重叠区域更大的测试图片。

3. SIFT 调用时报错：安装的是普通`opencv‑python`包，缺少扩展模块。
解决：卸载原有 OpenCV 库，重新安装`opencv‑contrib‑python`。

4. 变换之后部分图像内容缺失：未处理透视变换带来的负坐标，缺少平移矩阵。
解决：计算变换后全部角点的坐标极值，增加平移偏移量，把全部像素挪到画布的正坐标范围内。

四、实验心得
通本次 SIFT 特征匹配与拼接实验完整复现全景拼接的完整链路：特征提取→特征匹配→匹配对筛选→求解单应矩阵→透视投影变换→画布融合输出。
通过实验我理解到，图像拼接并不是简单把两张图片并排粘贴，核心是依靠两张图片重叠区域的特征点，求解出图像之间的透视几何变换，将不同视角的图像统一映射到同一个画布坐标系。
SIFT 算法提取的关键点拥有尺度不变、旋转不变的优良特性，当图像发生缩放、旋转时依旧可以完成特征匹配，是图像配准领域十分经典的算法。同时我也认识到原始匹配结果中天然存在大量误匹配，两道筛选环节必不可少：Lowe 比率测试从特征向量相似度层面过滤低质量匹配；RANSAC 算法从几何一致性层面剔除外点干扰，二者共同保障单应矩阵求解的可靠性。
实验过程也体会到很多细节会直接决定拼接成败：测试图片需要保证充足重叠区域，透视变换后必须处理负坐标问题；区分预览显示缩放和原始图像保存，不能为了显示而破坏输出图片质量。本次实验加深了我对局部特征检测、图像几何变换的理解，为后续图像配准、目标识别等计算机视觉相关任务打下实践基础
