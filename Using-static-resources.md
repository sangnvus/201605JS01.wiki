####0. What is the static resources?

Search [Google](http://google.com/)

####1. Where to put your static resources?

You have to put your static resources in `/src/main/webapp/res/def-theme`

####2. How to resolve static resources?
1. Using _jstl_ tag `c:url`:
    + Put this line at the beginning of your JSP: `<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core" %>`
    + Resolve static resources uri: `<c:url value="/res/path-to-your-file" />`
    + Eg: `<img src="<c:url value="/res/path-to-your-image-file" />" />`

2. Using _Spring_ tag `spring:url`:
    + Put this line at the beginning of your JSP: `<%@ taglib prefix="spring" uri="http://www.springframework.org/tags" %>`
    + Resolve static resources uri: `<spring:url value="/res/path-to-your-file" />`
    + Eg: `<img src="<spring:url value="/res/path-to-your-image-file" />" />`

3. Using `pageContext` variable:

Instead of using _jstl_ or _Spring_ tag, you can resolve resource uri by using this code snippet:
    
        ${pageContext.request.contextPath}/res/path-to-your-file
