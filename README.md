# OptimusAutomate_APIDataDashboard
"""
============================================================
  OPTIMUS AUTOMATE — Virtual Internship Program
  Python Programming Internship
  Task 4: API Data Dashboard

  Developer : Hira Sarwar
  Program   : Python Programming
  API used  : Open-Meteo (free, no key needed — weather)
              CoinGecko  (free, no key needed — crypto)
============================================================

Fetches live weather + crypto data, displays a rich
terminal dashboard, and auto-refreshes at a set interval.

Usage examples
--------------
  python api_dashboard.py                       # default: Karachi weather + top crypto
  python api_dashboard.py --city "Lahore"       # different city
  python api_dashboard.py --refresh 60          # refresh every 60 s
  python api_dashboard.py --coins btc,eth,bnb   # specific coins
  python api_dashboard.py --no-crypto           # weather only
"""

import argparse
import os
import sys
import time
from datetime import datetime
from typing import Optional

import requests

# ─── Helpers ──────────────────────────────────────────────

SESSION = requests.Session()
SESSION.headers.update({"User-Agent": "HiraSarwarDashboard/1.0"})


def fetch_json(url: str, params: dict = None, timeout: int = 10) -> Optional[dict | list]:
    try:
        resp = SESSION.get(url, params=params, timeout=timeout)
        resp.raise_for_status()
        return resp.json()
    except requests.RequestException as e:
        return None


def clear():
    os.system("cls" if os.name == "nt" else "clear")


def bar(value: float, max_val: float, width: int = 20, char: str = "█") -> str:
    filled = int(round((value / max_val) * width)) if max_val else 0
    return char * filled + "░" * (width - filled)


def fmt_price(value: float) -> str:
    if value >= 1_000:
        return f"${value:>12,.2f}"
    elif value >= 1:
        return f"${value:>12.4f}"
    else:
        return f"${value:>12.8f}"


def trend(change: float) -> str:
    if change > 0:
        return f"\033[32m▲ +{change:.2f}%\033[0m"
    elif change < 0:
        return f"\033[31m▼ {change:.2f}%\033[0m"
    return f"  {change:.2f}%"


# ─── Weather ──────────────────────────────────────────────

def geocode(city: str) -> Optional[tuple[float, float, str]]:
    data = fetch_json(
        "https://geocoding-api.open-meteo.com/v1/search",
        {"name": city, "count": 1, "language": "en", "format": "json"}
    )
    if data and data.get("results"):
        r = data["results"][0]
        return r["latitude"], r["longitude"], r.get("name", city)
    return None


WMO_CODES = {
    0: "Clear sky", 1: "Mainly clear", 2: "Partly cloudy", 3: "Overcast",
    45: "Foggy", 48: "Icy fog", 51: "Light drizzle", 53: "Drizzle",
    55: "Heavy drizzle", 61: "Light rain", 63: "Rain", 65: "Heavy rain",
    71: "Light snow", 73: "Snow", 75: "Heavy snow", 80: "Rain showers",
    81: "Heavy showers", 82: "Violent showers", 95: "Thunderstorm",
}


def fetch_weather(lat: float, lon: float) -> Optional[dict]:
    params = {
        "latitude": lat, "longitude": lon,
        "current": [
            "temperature_2m", "apparent_temperature", "relative_humidity_2m",
            "wind_speed_10m", "wind_direction_10m", "weathercode",
            "surface_pressure", "precipitation"
        ],
        "hourly": ["temperature_2m"],
        "forecast_days": 1,
        "timezone": "auto",
    }
    return fetch_json("https://api.open-meteo.com/v1/forecast", params)


def render_weather(data: dict, city: str):
    c = data.get("current", {})
    temp   = c.get("temperature_2m", "N/A")
    feels  = c.get("apparent_temperature", "N/A")
    hum    = c.get("relative_humidity_2m", "N/A")
    wind   = c.get("wind_speed_10m", "N/A")
    wdir   = c.get("wind_direction_10m", "N/A")
    wcode  = c.get("weathercode", 0)
    pres   = c.get("surface_pressure", "N/A")
    precip = c.get("precipitation", 0)
    desc   = WMO_CODES.get(wcode, "Unknown")

    # Mini hourly temp bar chart
    hourly_temps = data.get("hourly", {}).get("temperature_2m", [])[:24]
    if hourly_temps:
        mn, mx = min(hourly_temps), max(hourly_temps)
        chart_rows = []
        for i in range(0, len(hourly_temps), 3):
            t = hourly_temps[i]
            b = bar(t - mn, mx - mn if mx != mn else 1, width=12)
            chart_rows.append(f"  {i:02d}:00  {b}  {t:.1f}°C")

    print("\n  ╔══════════════════════════════════════════╗")
    print(f"  ║  🌤  Weather — {city:<26}║")
    print("  ╠══════════════════════════════════════════╣")
    print(f"  ║  Condition : {desc:<29}║")
    print(f"  ║  Temp      : {temp}°C  (feels like {feels}°C){'':<3}║")
    print(f"  ║  Humidity  : {hum}%{'':<30}║")
    print(f"  ║  Wind      : {wind} km/h  ({wdir}°){'':<15}║")
    print(f"  ║  Pressure  : {pres} hPa{'':<25}║")
    print(f"  ║  Precip    : {precip} mm{'':<28}║")
    if hourly_temps:
        print("  ╠══════════════════════════════════════════╣")
        print("  ║  Hourly Temperature (today){'':<15}║")
        for row in chart_rows:
            print(f"  ║{row:<44}║")
    print("  ╚══════════════════════════════════════════╝")


# ─── Crypto ───────────────────────────────────────────────

def fetch_crypto(coin_ids: list[str]) -> Optional[list]:
    ids = ",".join(coin_ids)
    return fetch_json(
        "https://api.coingecko.com/api/v3/coins/markets",
        {
            "vs_currency": "usd", "ids": ids,
            "order": "market_cap_desc", "sparkline": "false",
            "price_change_percentage": "24h",
        }
    )


DEFAULT_COINS = ["bitcoin", "ethereum", "binancecoin", "solana", "ripple"]


def render_crypto(coins: list):
    max_cap = max((c.get("market_cap", 0) or 0 for c in coins), default=1)
    print("\n  ╔══════════════════════════════════════════════════════════════════╗")
    print("  ║  💹  Cryptocurrency Prices (USD)                                 ║")
    print("  ╠══════════════════════════════════════════════════════════════════╣")
    print(f"  ║  {'Name':<14} {'Price':>14}  {'24h':>10}  {'Market Cap Bar':<22}║")
    print("  ╠══════════════════════════════════════════════════════════════════╣")
    for coin in coins:
        name   = coin.get("name", "?")[:13]
        price  = coin.get("current_price", 0) or 0
        chg    = coin.get("price_change_percentage_24h", 0) or 0
        cap    = coin.get("market_cap", 0) or 0
        b      = bar(cap, max_cap, width=18)
        chg_s  = f"+{chg:.2f}%" if chg > 0 else f"{chg:.2f}%"
        color  = "\033[32m" if chg > 0 else "\033[31m"
        reset  = "\033[0m"
        print(f"  ║  {name:<14} {fmt_price(price):>14}  {color}{chg_s:>10}{reset}  {b:<22}║")
    print("  ╚══════════════════════════════════════════════════════════════════╝")


# ─── Dashboard Loop ───────────────────────────────────────

def run_dashboard(city: str, coins: list[str], refresh: int, show_crypto: bool):
    geo = geocode(city)
    if not geo:
        print(f"  ✗ Could not find city: {city}")
        sys.exit(1)
    lat, lon, city_name = geo

    iteration = 0
    while True:
        clear()
        now = datetime.now().strftime("%Y-%m-%d  %H:%M:%S")
        iteration += 1

        print()
        print("  ╔══════════════════════════════════════════╗")
        print("  ║   🖥  API DATA DASHBOARD — Hira Sarwar   ║")
        print(f"  ║   Refreshed : {now}    ║")
        print(f"  ║   Cycle     : #{iteration:<4}  (every {refresh}s)        ║")
        print("  ╚══════════════════════════════════════════╝")

        # Weather
        wdata = fetch_weather(lat, lon)
        if wdata:
            render_weather(wdata, city_name)
        else:
            print("  ✗ Weather data unavailable.")

        # Crypto
        if show_crypto:
            cdata = fetch_crypto(coins)
            if cdata:
                render_crypto(cdata)
            else:
                print("  ✗ Crypto data unavailable (rate limit? try again shortly).")

        print(f"\n  Next refresh in {refresh}s … Press Ctrl+C to quit.\n")
        time.sleep(refresh)


# ─── CLI ──────────────────────────────────────────────────

def build_parser() -> argparse.ArgumentParser:
    p = argparse.ArgumentParser(
        description="Hira Sarwar — API Data Dashboard"
    )
    p.add_argument("--city", default="Karachi",
                   help="City name for weather (default: Karachi)")
    p.add_argument("--refresh", type=int, default=300,
                   help="Auto-refresh interval in seconds (default: 300)")
    p.add_argument("--coins", default=",".join(DEFAULT_COINS),
                   help="Comma-separated CoinGecko coin IDs "
                        "(default: bitcoin,ethereum,binancecoin,solana,ripple)")
    p.add_argument("--no-crypto", action="store_true",
                   help="Show weather only, skip crypto")
    return p


def main():
    print(__doc__)
    args = build_parser().parse_args()
    coin_list = [c.strip() for c in args.coins.split(",") if c.strip()]

    print(f"  Starting dashboard for Hira Sarwar…")
    print(f"  City: {args.city} | Coins: {coin_list} | Refresh: {args.refresh}s")
    time.sleep(1)

    try:
        run_dashboard(args.city, coin_list, args.refresh, not args.no_crypto)
    except KeyboardInterrupt:
        print("\n\n  Dashboard stopped. Goodbye, Hira! 👋\n")


if __name__ == "__main__":
    main()
