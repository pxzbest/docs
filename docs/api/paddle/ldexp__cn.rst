.. _cn_api_paddle_ldexp_:

ldexp\_
-------------------------------

.. py:function:: paddle.ldexp_(x, y, name=None)

Inplace 版本的 :ref:`cn_api_paddle_ldexp` API，对输入 `x` 采用 Inplace 策略。
更多关于 inplace 操作的介绍请参考 `3.1.3 原位（Inplace）操作和非原位操作的区别`_ 了解详情。

参数
::::::::::::

    - **x** (Tensor) - 多维 Tensor。数据类型为 float32、float64、int32、int64。
    - **y** (Tensor) - 多维 Tensor。通常为整数。也可以使用 `other` 作为参数别名，以兼容 PyTorch API。
    - **name** (str，可选) - 具体用法请参见 :ref:`api_guide_Name`，一般无需设置，默认值为 None。

.. _3.1.3 原位（Inplace）操作和非原位操作的区别: https://www.paddlepaddle.org.cn/documentation/docs/zh/develop/guides/beginner/tensor_cn.html#id3
