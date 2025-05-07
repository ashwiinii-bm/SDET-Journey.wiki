# Welcome to the SDET-Journey

## Playwright - Python 

In Playwright, sync and async refer to the two different programming models for interacting with the browser:

Sync (Synchronous) API:
1. Blocking calls: The sync API uses blocking calls, which means that the execution of the code is paused until the previous operation is completed.
2. Easier to use: The sync API is often easier to use, especially for simple automation tasks, as it allows for a more linear and straightforward coding style.

Async (Asynchronous) API:
1. Non-blocking calls: The async API uses non-blocking calls, which means that the execution of the code continues without waiting for the previous operation to complete.
2. More efficient: The async API can be more efficient, especially for complex automation tasks or when working with multiple browsers or pages, as it allows for concurrent execution of operations.

Choosing between Sync and Async:
1. Simple automation: For simple automation tasks, the sync API might be sufficient and easier to use.
2. Complex automation: For more complex automation tasks or when performance is critical, the async API might be a better choice.

Example:
Sync API:

from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page()
    page.goto("https://www.google.com")
    browser.close()


Async API:

import asyncio
from playwright.async_api import async_playwright

async def main():
    async with async_playwright() as p:
        browser = await p.chromium.launch()
        page = await browser.new_page()
        await page.goto("https://www.google.com")
        await browser.close()

asyncio.run(main())
