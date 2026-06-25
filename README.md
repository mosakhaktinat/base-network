# base-network
blockchain bas
# Crypto Price Checker + Portfolio Tracker
# Simple Python script for cryptocurrency data

import requests
import json
from datetime import datetime

def get_crypto_price(symbol="bitcoin"):
    """Fetch current price of a cryptocurrency"""
    url = f"https://api.coingecko.com/api/v3/simple/price"
    params = {
        "ids": symbol.lower(),
        "vs_currencies": "usd",
        "include_24hr_change": "true"
    }
    
    try:
        response = requests.get(url, params=params)
        response.raise_for_status()
        data = response.json()
        
        price = data[symbol.lower()]["usd"]
        change_24h = data[symbol.lower()].get("usd_24h_change", 0)
        
        return price, change_24h
    except Exception as e:
        print(f"Error fetching price: {e}")
        return None, None


def display_portfolio(portfolio):
    """Display portfolio value"""
    print("\n" + "="*50)
    print("CRYPTO PORTFOLIO TRACKER")
    print("="*50)
    print(f"Time: {datetime.now().strftime('%Y-%m-%d %H:%M:%S')}\n")
    
    total_value = 0
    
    for coin, amount in portfolio.items():
        price, change = get_crypto_price(coin)
        if price:
            value = price * amount
            total_value += value
            
            change_color = "🟢" if change >= 0 else "🔴"
            print(f"{coin.upper():<8} | ${price:,.2f} | {amount:.4f} units")
            print(f"          Value: ${value:,.2f}  {change_color} {change:+.2f}% 24h")
            print("-" * 50)
    
    print(f"\nTOTAL PORTFOLIO VALUE: ${total_value:,.2f} USD")
    print("="*50)


# Example Portfolio
my_portfolio = {
    "bitcoin": 0.0523,
    "ethereum": 1.45,
    "solana": 28.7,
    "cardano": 1250
}

if __name__ == "__main__":
    print("🚀 Crypto Portfolio Tracker Started\n")
    
    # Check single coin
    price, change = get_crypto_price("bitcoin")
    if price:
        print(f"Bitcoin (BTC) = ${price:,.2f} USD  |  24h: {change:+.2f}%")
    
    # Show full portfolio
    display_portfolio(my_portfolio)
    
    # You can add more coins here
    print("\nTip: Edit the 'my_portfolio' dictionary to track your own coins!")
