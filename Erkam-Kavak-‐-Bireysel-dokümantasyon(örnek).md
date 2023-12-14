##### 3.hafta görevi
- Opencv'de canny + contour detection methodları ile nesne tespiti yapılabiliyor: 

```python
gray= cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
edges= cv2.Canny(gray, 50, 200)
contours, hierarchy= cv2.findContours(edges.copy(), cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_NONE)
```
