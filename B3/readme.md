# RIKKEI AVIATION

## Folder Tree

```text
rikkei_aviation/
│
├── main.py
├── README.md
│
├── core/
│   ├── __init__.py
│   ├── logistics.py
│   └── manager.py
│
└── utils/
    ├── __init__.py
    ├── time_helper.py
    └── file_helper.py
```

## Vì sao không nên dùng from math import *

Tác hại:

- Gây ô nhiễm namespace.
- Dễ xảy ra xung đột tên hàm hoặc biến.
- Khó xác định hàm được import từ đâu.
- Làm giảm khả năng bảo trì chương trình.

Ví dụ:

```python
from math import *
```

Nên dùng:

```python
import math
```

hoặc

```python
from math import ceil
```

Cách import tường minh giúp code rõ ràng, dễ đọc và tránh lỗi Name Collision.