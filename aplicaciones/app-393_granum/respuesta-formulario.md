# Granum: respuesta del formulario

**Describe a technical issue you personally diagnosed and resolved for a B2B SaaS customer.**

At Kruger, I was the technical lead for order tracking on Urbano, a logistics platform in Ecuador with 5,000+ shipments a day. One day a customer told us they couldn't find their orders. They'd sent them through Urbano, but the tracker showed nothing.

So we talked to the courier. He was losing his internet connection, and the orders he registered offline never reached our system. That was the cause.

I fixed it with my team of 3, in the shipping module. We built an offline mode that saved each order on the courier's device, then sent it on its own when he was back online. It worked. The customer's orders showed up again.
