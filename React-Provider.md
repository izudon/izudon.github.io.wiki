[![](https://images-na.ssl-images-amazon.com/images/P/4873119383.09._PC__.jpg)](https://www.oreilly.co.jp/books/9784873119380/)

これの 6.4.4 節に詳しい。

[``./src/XxxProvider.js``](https://github.com/oreilly-japan/learning-react-2e-ja/blob/master/chapter-06/6.4/6.4.4/src/ColorProvider.js)
```javascript
import React, { createContext, useState, useContext } from "react";
import xxxData from "./xxx-data.json";

const XxxContext = createContext();
export const useXxx = () => useContext(XxxContext);

export default function XxxProvider ({ children }) {
    :
  return (
    <XxxContext.Provider value={{ xxxs, setXxxs }}>
      {children}
    </XxxContext.Provider >
  );
}
```

[``./src/index.js``](https://github.com/oreilly-japan/learning-react-2e-ja/blob/master/chapter-06/6.4/6.4.4/src/index.js)
```javascript
  :
import XxxProvider from "./XxxProvider"; // ADD

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <XxxProvider>
      <App />
    </XxxProvider>
  </React.StrictMode>
);

// If you want to start measuring performance in your app, pass a function
// to log results (for example: reportWebVitals(console.log))
// or send to an analytics endpoint. Learn more: https://bit.ly/CRA-vitals
reportWebVitals();
```
