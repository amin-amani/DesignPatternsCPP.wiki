set configuration to X64

go to project properties -> vc++ directories -> include directories 

C:\opencv\build\include;

go to project properties -> vc++ directories -> Library Directories

C:\opencv\build\x64\vc15\lib

go to project properties -> linker -> input -> Aditioanl Dependencies

opencv_world454d.lib

add   C:\opencv\build\x64\vc15\bin as dll path tosystem properties

```

#include <iostream>

#include <opencv2/core/core.hpp>
#include <opencv2/highgui/highgui.hpp>
#include <opencv2/imgproc.hpp>
#include <iostream>

using namespace cv;
using namespace std;

int main()
{
	Mat image = Mat::zeros(300, 600, CV_8UC3);
	circle(image, Point(250, 150), 100, Scalar(0, 255, 128), -100);
	circle(image, Point(350, 150), 100, Scalar(255, 255, 255), -100);
	imshow("Display Window", image);
	waitKey(0);
	return 0;
}

```
link:

https://subwaymatch.medium.com/adding-opencv-4-2-0-to-visual-studio-2019-project-in-windows-using-pre-built-binaries-93a851ed6141
