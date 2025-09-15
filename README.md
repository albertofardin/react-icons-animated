# react-icons-animated

Collection of animated icons to use in React apps.

## Get Started

Follow these simple steps:

### 1. Install the npm package

You can also install it via yarn.

```sh
npm i react-icons-animated
```

### 2. Create button and hookup icon

The libary is built with TypeScript, intellisense shows available icons.

```ts
import { BurgerClose as Icon } from "react-icons-animated";

import { useState } from "react";

export const App = () => {
  const [isClosed, setIsClosed] = useState<boolean>(false);

  return (
    <button
      onClick={() => setIsClosed(!isClosed)}
      style={{
        width: "50px",
        height: "50px",
        display: "grid",
        placeItems: "center",
      }}
    >
      <Icon isClosed={isClosed} />
    </button>
  );
};
```
