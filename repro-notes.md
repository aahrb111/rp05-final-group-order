I tested order_status(99) and order_status(100) on both branches.

Before the fix (main): 99 SAR returned ready, which is wrong. 100 SAR returned ready, which is correct.

After the fix (fix-order-status): 99 SAR returned on_hold and 100 SAR returned ready. Both match the expected results.
