

## Comparing agent coding 
I wanted to see how a full open source local stack would compare to the best proprietary stack.

I created an inventory app feeding the same prompt to ClaudeCode on Opus5.5 and opencode on Qwen3.8 27B NVFP4 running on NVIDIA DGX Spark
```
We want to create an inventory system for a variety of items such as electronic components, electrical wire, tools and so on.   We want to define categories and assign appropriate fields to each category.


A PWA front end allows to search for items, produce inventory reports, set aside parts for specific projects and scan barcodes and QR codes when run on a phone. We want to use svelte as the framework for the PWA.


We envision a record with a SKU field as the primary key, a quantity on hand field and a JSON object that contains the custom fields. We should be able to use SQLite and Postgres as the backend databases.


Create a plan called 2026-11-17-inventory-app-plan.md
```
The results are [here - opencode](https://github.com/valeriod/inventory_opencode) and [here - claude](https://github.com/valeriod/inventory_claude)

My first take is that while ClaudeCode delivered a more polished and feature-rich app but I can easily add the same features by prompting OpenCode