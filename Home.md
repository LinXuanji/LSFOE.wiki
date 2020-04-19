# Welcome to the LSFOE wiki!
LSFOE is an ellipse fitting back-end system based on least squares written in C ++. The system supports positioning of overlapping elliptical targets based on binocular vision (especially small tomatoes), and provides a set of inverse solution algorithms for posture from the starting point to the target point of the 6-degree-of-freedom manipulator.
***
# **LSFOE API**
***
## class Ellipses
class Ellipses Provides a method interface for least squares ellipse fitting and has been included in the **"ellipsesfitting.h"**
### method
* **GetBoundaryPoints**
* **BuildUnknownNumberMat**
* **SolveEllipses**
* **FittingSolution**

`void GetBoundaryPoints(std::vector<cv::Point2f> boundarypoints)`  
@bref:Get the boundary point set. Use this function to import the collected target boundary point set into the class for processing.  
@param:[boundarypoints] [target boundary points] [vector<cv::Point2f>]  
`void BuildUnknownNumberMat()`  
@bref:Create an unknown number matrix, Use the introduced boundary point set to establish a 6 row boundary point size column's unknown number Matrix X, X = [x^2,x*y,y^2,x,y,1]T.  
`void SolveEllipses()`  
@bref:Solve ellipse geometric parameters Calculate the parameters of the ellipse equation and fit the ellipse.  
`ellippara FittingSolution()`  
@bref:Returns the ellipse geometry parameters.  
@return:[ellippara] [structure ellippara]  
```
typedef struct ellip  
{  
	double xc;    //Geometric center x
	double yc;    //Geometric center y
	double ma;    //Geometric center x
	double sma;   //Long axis
	double theta; //Short axis
}ellippara;
```  
### function
* **eig**  
`void eig(cv::Mat A, cv::Mat& L, cv::Mat& V)`  
@bref:Solve the matrix eigenvalues and eigenvectors  
@param:[A] [Input the matrix to be solved] [Mat]  
@param:[L] [Output the diagonal matrix of eigenvalues] [Mat]  
@param:[V] [Output the eigenvector matrix] [Mat]  
