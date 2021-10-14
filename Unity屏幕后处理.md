# 1.什么是屏幕后处理？
屏幕后处理指的是渲染完整个场景得到屏幕图像后，再对整个图像进行一系列操作，实现各种屏幕特效。使用这种技术可以为游戏画面添加更多效果，例如：**调整屏幕亮度、饱和度、对比度，边缘检测、高斯模糊、运动模糊**等。

# 2.在unity中如何实现屏幕后处理？
> 1.得到场景渲染后的屏幕图像，Unity抓取屏幕的接口OnRenderImage函数。

    // unity抓取屏幕的接口，函数内部自定义处理过程，该接口所在脚本必须挂在camera上。
    // src是抓取屏幕后的纹理存储的对象， dest经过处理后的纹理存储的对象（最终使用该纹理渲染到屏幕）
    void OnRenderImage(RenderTexture src, RenderTexture dest)

***
> 2.将得到的渲染纹理通过函数中一系列操作后，绘制到目标渲染纹理，最终绘制到屏幕上。在OnRenderImage函数中，通常利用Garphics.Blit函数来完成对渲染纹理的处理。

    // source是源纹理
    // dest目标纹理
    // mat处理纹理所用的材质，若为空则处理完纹理后不储存在目标纹理中，而是直接渲染到屏幕
    // pass处理纹理所用的pass（-1代表以此使用所有pass进行处理，否则为对应的pass序号）
    public static void Blit(Texture source, RenderTexture dest);
    public static void Blit(Texture source, RenderTexture dest, Material mat, int pass = -1);
    public static void Blit(Texture source, Material mat, int pass = -1);

    // 用法
    void OnRenderImage(RenderTexture src, RenderTexture dest)
    {
        // Read pixels from the source RenderTexture, apply the material, copy the updated results to the destination RenderTexture
        Graphics.Blit(src, dest, mat);
    }

# 3.调整屏幕亮度、饱和度、对比度
1. 