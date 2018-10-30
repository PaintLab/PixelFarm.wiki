Triangles 

http://www.informit.com/articles/article.aspx?p=2111395&seqNum=2

![opengl primitives](http://ptgmedia.pearsoncmg.com/images/chap3_9780321902924/elementLinks/03fig13.jpg)

Romboid(Kite)

https://en.wikipedia.org/wiki/Kite_(geometry)

Curves

http://visualcomputing.yonsei.ac.kr/papers/1997/compare.pdf

Drawing Antialiased Line

https://www.mapbox.com/blog/drawing-antialiased-lines/

Colors

http://www.poynton.com/notes/links/color-links.html

Vectors

http://farside.ph.utexas.edu/Books/Euclid/Elements.pdf

https://www.topcoder.com/community/data-science/data-science-tutorials/geometry-concepts-line-intersection-and-its-applications/

http://www.mathcentre.ac.uk/resources/uploaded/sigma-matrices8-2009-1.pdf

https://www.mathsisfun.com/algebra/systems-linear-equations-matrices.html

http://mathworld.wolfram.com/MatrixEquation.html

http://www.scratchapixel.com/lessons/3d-basic-rendering/perspective-and-orthographic-projection-matrix/projection-matrices-what-you-need-to-know-first


SVG 

https://svgwg.org/svg2-draft/painting.html

https://www.w3.org/TR/css-writing-modes-3/


Joinery

https://woodworking.stackexchange.com/questions/474/what-is-the-difference-between-a-beveled-and-a-mitered-edge

http://sbebuilders.blogspot.com/2013/09/hip-valley-roof-framing-example-1.html

http://sbebuilders.blogspot.com/

---
 
Porter-Duff Composition:

https://keithp.com/~keithp/porterduff/p253-porter.pdf

https://de.wikipedia.org/wiki/Porter-Duff_Composition

http://ssp.impulsetrain.com/porterduff.html

---
OpenGL ES 2.0

https://www.khronos.org/opengles/sdk/docs/reference_cards/OpenGL-ES-2_0-Reference-card.pdf

---

OpenGL VBO

https://www.opengl.org/discussion_boards/showthread.php/185088-Vertex-Array-Object-vs-Vertex-Buffer-Object

https://www.khronos.org/opengl/wiki/Tutorial2:_VAOs,_VBOs,_Vertex_and_Fragment_Shaders_(C_/_SDL)

http://www.songho.ca/opengl/gl_vbo.html

https://www.khronos.org/opengl/wiki/Vertex_Specification_Best_Practices

https://developer.apple.com/library/content/documentation/3DDrawing/Conceptual/OpenGLES_ProgrammingGuide/TechniquesforWorkingwithVertexData/TechniquesforWorkingwithVertexData.html

---

Vulkan APIs
https://software.intel.com/en-us/articles/api-without-secrets-introduction-to-vulkan-part-1


GLSL Blur Filter

https://software.intel.com/en-us/blogs/2014/07/15/an-investigation-of-fast-real-time-gpu-based-image-blur-algorithms

http://rastergrid.com/blog/2010/09/efficient-gaussian-blur-with-linear-sampling/

http://www.geeks3d.com/20100909/shader-library-gaussian-blur-post-processing-filter-in-glsl/

http://blog.db-in.com/all-about-opengl-es-2-x-part-2/

http://webglfundamentals.org/webgl/lessons/webgl-image-processing-continued.html

Pixel Layout in Little-Endian Machine

http://stackoverflow.com/questions/8104461/pixelformat-format32bppargb-seems-to-have-wrong-byte-order

>Pixel data is ARGB, 1 byte for alpha, 1 for red, 1 for green, 1 for blue. Alpha is the most significant byte, >blue is the least significant. On a little-endian machine, like yours and many others, the little end is >stored first so the byte order is bb gg rr aa. So 0 0 255 255 equals blue = 0, green = 0, red = 255, alpha = >255. That's red.

>This endian-ness order detail disappears when you cast bd.Scan0 to an int* (pointer-to-integer) since integers >are stored little-endian as well.

Signed Distance Field

http://www.valvesoftware.com/publications/2007/SIGGRAPH2007_AlphaTestedMagnification.pdf

http://http.developer.nvidia.com/GPUGems3/gpugems3_ch34.html

https://www.eventbrite.com/engineering/its-2015-and-drawing-text-is-still-hard-webgl-threejs/

https://github.com/libgdx/libgdx/wiki/Distance-field-fonts

https://www.mapbox.com/blog/text-signed-distance-fields/

http://forum.libcinder.org/#Topic/23286000001127007

https://www.youtube.com/watch?v=CGZRHJvJYIg

https://github.com/paulhoux/Cinder-Samples/tree/master/TextRendering

Multi-channel signed distance field

https://lambdacube3d.wordpress.com/2014/11/12/playing-around-with-font-rendering/

http://computergraphics.stackexchange.com/questions/306/sharp-corners-with-signed-distance-fields-fonts

https://github.com/Chlumsky/msdfgen

http://www.codeproject.com/Articles/1002533/Antialiasing-with-a-Signed-Distance-Field


GPU Text Rendering with Vector Texture

http://wdobbie.com/post/gpu-text-rendering-with-vector-textures/
>The previous two techniques(1) were based on taking the original glyph description, which is a list of bezier curves, and using the CPU to produce an image of it that can be consumed by the GPU. What if we let the GPU render from the original vector data?

(1)= font atlas, pixel-based signed distance fields

http://wdobbie.com/post/gpu-text-rendering-with-vector-textures-details/

http://wdobbie.com/pdf/

http://www.pouet.net/topic.php?which=9119

https://twitter.com/adamjsimmons

https://www.shadertoy.com/view/ltXSDB

Scanline Rasterization

http://josiahmanson.com/research/scanline_rasterization/scanline_rasterization.pdf

Enable OpenGL ES Extensions

https://www.khronos.org/registry/gles/extensions/OES/OES_standard_derivatives.txt

https://github.com/AnalyticalGraphicsInc/cesium/issues/745

https://developer.mozilla.org/en-US/docs/Web/API/OES_standard_derivatives

https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Using_Extensions

Draw Text

http://jcgt.org/published/0002/01/04/paper.pdf

http://www.antigrain.com/research/font_rasterization/

http://iristech.co/fonts/

http://iristech.co/font-focus/

http://www.msr-waypoint.net/en-us/um/people/cloop/LoopBlinn05.pdf

http://jcgt.org/published/0002/01/04/paper.pdf
(Journal of Computer Graphics Techniques
Higher Quality 2D Text Rendering
Vol. 2, No. 1, 2013)

http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.403.5191&rep=rep1&type=pdf
(GPU-accelerated Path Rendering
Mark J. Kilgard
Jeff Bolz
NVIDIA Corporation)

http://prideout.net/blog/?p=22 (The Little Grasshopper Antialiased Cel Shading)

http://computergraphics.stackexchange.com/questions/61/what-is-fwidth-and-how-does-it-work

Glyph, GPU accelerated Font Rendering

https://vimeo.com/83732058

Microsoft Universal Shaping Engine

https://www.microsoft.com/typography/OpenTypeDev/USE/intro.htm

The Raster Tragedy at Low-Resolution Revisited

http://www.beatstamm.com/Typography/index.htm

DirectWrite Text Rendering in Firefox 6

https://blog.mozilla.org/nattokirai/2011/08/11/directwrite-text-rendering-in-firefox-6/

Manipulating colors in .NET - Part 1

http://www.codeproject.com/Articles/19045/Manipulating-colors-in-NET-Part

Race condition with static class

http://stackoverflow.com/questions/9792163/race-condition-with-static-class/9792537#9792537

https://ericlippert.com/2013/01/31/the-no-lock-deadlock/

---
Win32's Bitblt

https://msdn.microsoft.com/en-us/library/windows/desktop/dd183402(v=vs.85).aspx

--- 
Host .net runtime

https://github.com/dotnet/docs/tree/master/samples/core/hosting

http://druss.co/2016/08/deploy-and-run-net-core-application-without-installed-runtime-self-contained-applications/

---
Google C++ style

https://google.github.io/styleguide/cppguide.html

--

C++ Made Easier: The Rule of Three

http://www.drdobbs.com/c-made-easier-the-rule-of-three/184401400


----
UI

https://github.com/prepare/opendiagram


https://github.com/prepare/Krypton

----

http://burtleburtle.net/bob/hash/perfect.html

---

https://stackoverflow.com/questions/553244/programmatic-way-to-get-all-the-available-languages-in-satellite-assemblies

---
 
Premultiplied alpha:

https://microsoft.github.io/Win2D/html/PremultipliedAlpha.htm

https://blogs.msdn.microsoft.com/shawnhar/2009/11/06/premultiplied-alpha/

https://blogs.msdn.microsoft.com/shawnhar/2009/11/07/premultiplied-alpha-and-image-composition/

https://gamedev.stackexchange.com/questions/129213/color-spaces-should-colors-be-converted-to-linear-color-before-applying-premult

http://ssp.impulsetrain.com/gamma-premult.html

---

https://taylorpetrick.com/portfolio/webgl/convolution

---
CreateDIBSection function

https://msdn.microsoft.com/en-us/library/windows/desktop/dd183494(v=vs.85).aspx

 

Chromium's GPU Accelerated Compositing in Chrome

https://www.chromium.org/developers/design-documents/gpu-accelerated-compositing-in-chrome


Chromium's slimming-paint

https://www.chromium.org/blink/slimming-paint

---


https://gamedev.stackexchange.com/questions/18777/how-do-i-implement-anti-aliasing-in-opengl

http://www.iryoku.com/mlaa/

http://www.iryoku.com/smaa/

http://iryoku.com/aacourse/

https://mattdesl.svbtle.com/drawing-lines-is-hard

http://cgg.mff.cuni.cz/projects/SkylightModelling/

---

Adaptive Temporal Antialiasing (2018)

https://casual-effects.com/research/Marrs2018Antialias/Marrs2018Antialias.pdf



---

http://www.realtimerendering.com/blog/webgl-2-new-features/



https://mattdesl.svbtle.com/

https://mattdesl.svbtle.com/material-design-on-the-gpu

http://www.angelcode.com/products/bmfont/

---
https://www.disneyanimation.com/technology/innovations/hyperion

---
https://software.intel.com/en-us/blogs/2013/10/10/conservative-morphological-anti-aliasing-cmaa

---
gamma

http://blog.johnnovak.net/2016/09/21/what-every-coder-should-know-about-gamma/

https://codelab.wordpress.com/2012/10/26/color-space-linearity-and-gamma-correction/

https://gamedevelopment.tutsplus.com/articles/gamma-correction-and-why-it-matters--gamedev-14466

https://gamedev.stackexchange.com/questions/74324/gamma-space-and-linear-space-with-shader

https://www.g-truc.net/post-0263.html

https://jmonkeyengine.github.io/wiki/jme3/advanced/jme3_srgbpipeline.html

https://www.w3.org/Graphics/Color/sRGB.html

https://docs.microsoft.com/en-us/windows/uwp/gaming/port-from-opengl-es-2-0-to-directx-11-1

https://stackoverflow.com/questions/2508818/how-to-debug-a-glsl-shader
 


https://www.davrous.com/2013/06/13/tutorial-series-learning-how-to-write-a-3d-soft-engine-from-scratch-in-c-typescript-or-javascript/

---

How a TV Works in Slow Motion - The Slow Mo Guys https://www.youtube.com/watch?v=3BJU2drrtCM

---

https://docs.microsoft.com/en-us/cpp/ide/deploying-native-desktop-applications-visual-cpp

https://blogs.msdn.microsoft.com/astebner/2010/10/20/mailbag-how-to-perform-a-silent-install-of-the-visual-c-2010-redistributable-packages/



---
Curve Flattener

http://tsunami.cis.usouthal.edu/~hain/general/Publications/Bezier/bezier%20cccg04%20paper.pdf

http://antigrain.com/research/adaptive_bezier/

https://pdfs.semanticscholar.org/afa0/260d90f4976cb902d8fd0da1313f7c1b3b51.pdf

---
Splines

https://www.tinaja.com/cubic01.shtml

https://pomax.github.io/bezierinfo/en-GB/

---
Polygon HitTest

https://stackoverflow.com/questions/217578/how-can-i-determine-whether-a-2d-point-is-within-a-polygon

https://stackoverflow.com/questions/217578/how-can-i-determine-whether-a-2d-point-is-within-a-polygon

https://wrf.ecse.rpi.edu//Research/Short_Notes/pnpoly.html

https://wrf.ecse.rpi.edu/pmwiki/pmwiki.php

--- 
Image Tracing , Bitmap to Vector

http://potrace.sourceforge.net/potrace.pdf , please note that the original potrace implementation is GPL code!,
(I just add potrace doc paper, I don't use/see the actual code.)


---
Debug Tips:

https://github.com/SixLabors/Shapes/pull/43#issuecomment-390358702

A Brief History of .NET Standard:

https://blog.xamarin.com/history-dot-net-standard/?utm_source=vs_developer_news&utm_medium=referral


---
Using OpenGL ES 2.0 on the Raspberry Pi without X windows. 

https://benosteen.wordpress.com/2012/04/27/using-opengl-es-2-0-on-the-raspberry-pi-without-x-windows/


---

http://www.reedbeta.com/blog/antialiasing-to-splat-or-not/

https://stackoverflow.com/questions/14456809/apply-clippath-to-transformed-g-element

https://www.sarasoueidan.com/blog/css-svg-clipping/

---


http://www.albahari.com/threading/part2.aspx

https://stackoverflow.com/questions/18333885/threadstatic-v-s-threadlocalt-is-generic-better-than-attribute


---

http://tylerbrooksdesigns.com/projects/icon-font/

https://learnopengl.com/Advanced-OpenGL/Anti-Aliasing


---



see some useful doc about gles3 =>

http://www.realtimerendering.com/blog/webgl-2-new-features/

https://github.com/shrekshao/MoveWebGL1EngineToWebGL2/blob/master/Move-a-WebGL-1-Engine-To-WebGL-2-Blog-1.md

https://github.com/shrekshao/MoveWebGL1EngineToWebGL2/blob/master/Move-a-WebGL-1-Engine-To-WebGL-2-Blog-2.md


https://developer.apple.com/library/archive/documentation/3DDrawing/Conceptual/OpenGLES_ProgrammingGuide/AdoptingOpenGLES3/AdoptingOpenGLES3.html

https://www.khronos.org/registry/OpenGL/extensions/EXT/EXT_multisampled_render_to_texture.txt

https://www.khronos.org/registry/OpenGL/extensions/APPLE/APPLE_framebuffer_multisample.txt

https://learnopengl.com/Advanced-OpenGL/Anti-Aliasing

https://learnopengl.com/Advanced-OpenGL/Framebuffers

http://www.g-truc.net/

---
sRGB

https://en.wikipedia.org/wiki/SRGB

https://www.pantone.com/the-srgb-color-space

https://www.g-truc.net/post-0263.html

https://developer.nvidia.com/gpugems/GPUGems3/gpugems3_ch24.html

https://www.w3.org/Graphics/Color/sRGB.html

http://blog.johnnovak.net/2016/09/21/what-every-coder-should-know-about-gamma/


https://www.khronos.org/registry/OpenGL/extensions/EXT/EXT_texture_sRGB.txt

 >  ...
    Conventional texture formats assume a linear color space.  So for
    a conventional internal texture format such as GL_RGB8, the 256
    discrete values for each 8-bit color component map linearly and
    uniformly to the [0,1] range.

>    The sRGB color space is based on typical (non-linear) monitor
    characteristics expected in a dimly lit office.  It has been
    standardized by the International Electrotechnical Commission (IEC)
    as IEC 61966-2-1. The sRGB color space roughly corresponds to 2.2
    gamma correction. ...


https://bartwronski.com/2018/05/14/checkerboard-rendering-rotated-anti-aliasing-and-grid-frequencies/


---
https://www.opengl.org/archives/resources/features/KilgardTechniques/oglpitfall/

https://01.org/beignet/blogs/mkollaro/2017/how-modern-opengl-and-gpus-work

https://stackoverflow.com/questions/25457323/how-to-rasterize-opengl-triangle-on-half-integer-pixels-centers
