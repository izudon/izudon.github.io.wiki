[![](https://images-na.ssl-images-amazon.com/images/P/4873119383.09._PC__.jpg)](https://www.oreilly.co.jp/books/9784873119380/)

これの 6.4.4 節に詳しい。

``./src/XxxProvider.js``
```javascript
import React, { createContext, useState, useContext } from "react";
import xxxData from "./xxx-data.json";

const XxxContext = createContext();
export const useXxx = () => useContext(XxxContext);

export default function XxxProvider ({ children }) {
  const [xxxs, setXxxs] = useState(xxxData);
  return (
    <XxxContext.Provider value={{ xxxs, setXxxs }}>
      {children}
    </XxxContext.Provider >
  );
}
```

``./src/index.js``
```javascript
import React from "react";
import ColorProvider from "./ColorProvider";
   
import { render } from "react-dom";
import App from "./App";
render(
  <XxxProvider>
    <App />
  </ColorProvider>,
  document.getElementById("root")
);
```
