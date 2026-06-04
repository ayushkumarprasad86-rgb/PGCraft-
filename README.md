1|{
2|  "theme": "DARK",
3|  "archetype": "7 (Electric & Neon) - Gaming Variant",
4|  "domain_context": "Minecraft Server E-Commerce (Gaming)",
5|  "typography": {
6|    "heading_font": "Unbounded",
7|    "body_font": "Outfit",
8|    "scale": {
9|      "h1": "text-4xl sm:text-5xl lg:text-6xl tracking-tighter font-black",
10|      "h2": "text-2xl sm:text-3xl lg:text-4xl tracking-tight font-bold",
11|      "h3": "text-xl sm:text-2xl font-semibold",
12|      "body": "text-base leading-relaxed",
13|      "small": "text-sm tracking-wide uppercase"
14|    },
15|    "rules": "Headings must use tight letter spacing. Variable font weights if possible. Use 'Unbounded' for an electric, blocky, tech-forward gaming feel."
16|  },
17|  "colors": {
18|    "background": "bg-neutral-950",
19|    "surface": "bg-neutral-900",
20|    "surface_hover": "bg-neutral-800",
21|    "primary": "bg-cyan-500",
22|    "primary_hover": "hover:bg-cyan-400",
23|    "text_primary": "text-white",
24|    "text_secondary": "text-neutral-400",
25|    "border": "border-white/10",
26|    "accent_glow": "shadow-[0_0_15px_rgba(6,182,212,0.5)]",
27|    "item_tiers": {
28|      "hero": { "color": "text-emerald-400", "border": "border-emerald-500/50", "glow": "drop-shadow-[0_0_8px_rgba(16,185,129,0.5)]" },
29|      "vip": { "color": "text-amber-400", "border": "border-amber-500/50", "glow": "drop-shadow-[0_0_8px_rgba(245,158,11,0.5)]" },
30|      "elite": { "color": "text-indigo-400", "border": "border-indigo-500/50", "glow": "drop-shadow-[0_0_8px_rgba(99,102,241,0.5)]" },
31|      "mythical": { "color": "text-rose-400", "border": "border-rose-500/50", "glow": "drop-shadow-[0_0_8px_rgba(244,63,94,0.5)]" },
32|      "divine": { "color": "text-cyan-300", "border": "border-cyan-400/50", "glow": "drop-shadow-[0_0_8px_rgba(34,211,238,0.5)]" },
33|      "legendary": { "color": "text-amber-300", "border": "border-amber-400/50", "glow": "drop-shadow-[0_0_8px_rgba(251,191,36,0.5)]" },
34|      "mythic": { "color": "text-fuchsia-400", "border": "border-fuchsia-500/50", "glow": "drop-shadow-[0_0_8px_rgba(217,70,239,0.5)]" },
35|      "immortal": { "color": "text-red-500", "border": "border-red-600/50", "glow": "drop-shadow-[0_0_8px_rgba(239,68,68,0.5)]" }
36|    }
37|  },
38|  "spacing_and_layout": {
39|    "general": "Generous spacing. Sections should be padded with py-20 or py-24.",
40|    "bento_grid": "grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6",
41|    "container": "max-w-7xl mx-auto px-4 sm:px-6 lg:px-8",
42|    "card_padding": "p-6"
43|  },
44|  "surfaces_and_borders": {
45|    "navbar": "Crystal Glass variant: bg-neutral-950/80 backdrop-blur-xl border-b border-white/10. Sticky top with z-50.",
46|    "cards": "Retro-Futurism: Dark neutral-900 backgrounds with tier-specific borders (e.g. border-emerald-500/50). On hover, borders become 100% opaque and project a drop-shadow glow matching the tier color.",
47|    "buttons": "Flat solid background with sharp borders (rounded-sm or rounded-md max to fit blocky aesthetic). Use primary cyan-500 for main actions. Active states must scale down (active:scale-95).",
48|    "inputs": "Shadcn UI default modified to bg-neutral-900 border-neutral-700 text-white focus:border-cyan-500 focus:ring-1 focus:ring-cyan-500."
49|  },
50|  "animations": {
51|    "hover": "transition-all duration-300 ease-out",
52|    "card_hover": "hover:-translate-y-1 hover:shadow-lg",
53|    "active": "active:scale-95",
54|    "marquee": "Use react-fast-marquee for a subtle kinetic texture in the background of the hero section if needed."
55|  },
56|  "media": {
57|    "images": [
58|      {
59|        "category": "hero_background",
60|        "url": "https://images.unsplash.com/photo-1718376282542-18ce413f9f37?crop=entropy&cs=srgb&fm=jpg&ixid=M3w4NjA1MDZ8MHwxfHNlYXJjaHwxfHxtaW5lY3JhZnQlMjBsYW5kc2NhcGUlMjBuaWdodHxlbnwwfHx8fDE3ODA1MTQ4OTd8MA&ixlib=rb-4.1.0&q=85",
61|        "description": "Minecraft-style night sky landscape. Must have bg-black/60 overlay minimum for text contrast."
62|      },
63|      {
64|        "category": "rank_icon",
65|        "url": "https://images.unsplash.com/photo-1616922446456-575069ed35b3?crop=entropy&cs=srgb&fm=jpg&ixid=M3w4NTYxOTJ8MHwxfHNlYXJjaHwzfHxnbG93aW5nJTIwY3J5c3RhbCUyMGdlbXxlbnwwfHx8fDE3ODA1MTQ4OTd8MA&ixlib=rb-4.1.0&q=85",
66|        "description": "Glowing purple gem representing a premium server rank."
67|      },
68|      {
69|        "category": "key_icon",
70|        "url": "https://images.pexels.com/photos/366791/pexels-photo-366791.jpeg?auto=compress&cs=tinysrgb&dpr=2&h=650&w=940",
71|        "description": "Glowing wooden chest representing crate keys."
72|      }
73|    ]
74|  },
75|  "components_instructions": {
76|    "Navbar": "Sticky top navigation. Includes 'Pgcraft' text logo in Unbounded font. Links: Ranks, Keys. CTA: Cart sheet trigger (with item count badge) and Login/Dashboard button.",
77|    "HeroSection": "Full width banner using hero_background image with heavy overlay (bg-black/60). Display h1 'Pgcraft Store'. Below it, a badge or button showing IP 'pgcraft.treemc.host:25565' with a click-to-copy function (use lucide-react copy icon) and toast notification on success.",
78|    "ProductCatalog": "Two sections (Ranks & Keys) using a 4-column grid. Each card displays the tier name, price in 'rs' (INR), tier-specific color accents, and an 'Add to Cart' button. Ranks: Hero, VIP, Elite, Mythical. Keys: Divine, Legendary, Mythic, Immortal.",
79|    "CartSheet": "Use Shadcn Sheet component. Displays cart items, quantity controls, total amount, and a 'Proceed to Checkout' CTA.",
80|    "CheckoutFlow": "A form collecting Minecraft Username. Payment method is fixed to UPI. Display a manual payment instruction (e.g., 'Pay via UPI to example@upi') or a placeholder QR code. 'Confirm Payment' button creates the order.",
81|    "UserDashboard": "Uses Shadcn Tabs (Order History, Profile). Order history table shows Order ID, Items, Total (rs), and Status (Pending/Completed).",
82|    "AdminPanel": "A protected route. Displays a data table of all user orders. Admin can click an action to mark an order 'Completed' (indicating they gave the item in-game)."
83|  },
84|  "icons_library": "lucide-react",
85|  "testing_rules": "All interactive elements MUST have data-testid attributes (e.g., data-testid='copy-ip-button', data-testid='add-to-cart-hero')."
86|}
[End of file]
