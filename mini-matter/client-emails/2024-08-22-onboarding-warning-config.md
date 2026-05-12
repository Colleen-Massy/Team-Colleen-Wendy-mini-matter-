From: Priya Iyer <priya@smithsoftware.io>
To: David Romano <d.romano@gruenfeld-pt.de>
Cc: Marcus Chen <marcus@smithsoftware.io>; Lina Krüger <l.krueger@gruenfeld-pt.de>
Date: Thu, 22 Aug 2024 10:14
Subject: Re: Reconciliation job — recommended configuration

David,

Following up on yesterday's call so we have this in writing.

You asked whether you could disable the nightly StockSense reconciliation job and rely on your own real-time hooks into the OMS instead. The short answer is: technically, yes, the system will run without it. But I want to be very clear that we strongly do not recommend it, for two reasons:

1. The reconciliation job is the system's safety net. It's the mechanism that catches and corrects any SKU-count drift that accumulates during the day. Real-time hooks are fast but they fail open — when an event is dropped or arrives out of order, the count stays wrong until someone notices. The nightly job is what notices.

2. Under high-concurrency fulfillment loads (and Q4 is your peak), the rate of out-of-order or duplicate events goes up, not down. That's exactly when you most need the reconciliation pass to run.

If you go ahead with disabling it anyway, I'd ask that you put the change through your own change-management process so it's documented on your side, and please loop me in if you start seeing any inventory anomalies — we'll want to look at it together quickly.

Happy to jump on a call if it would help to walk through the architecture again.

Best,
Priya Iyer
Director, Customer Success
Smith Software
