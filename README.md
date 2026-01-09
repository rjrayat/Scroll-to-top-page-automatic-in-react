# Scroll to the top page automatically in React
```
import { useEffect } from "react";
import { useLocation } from "react-router";
```

```
const ScrollToTop = () => {
  const { pathname } = useLocation();

  useEffect(() => {
    // Page change holei scroll top-e chole jabe
    window.scrollTo(0, 0);
  }, [pathname]); // Pathname change it will go to top

  return null;
};

export default ScrollToTop;
```
