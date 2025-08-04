# Crypto-Staking-Simulation-Tool
# This Python script simulates the long-term growth of a cryptocurrency investment that includes staking rewards and price volatility. It fetches real-time crypto prices from the CoinGecko API, models daily price changes based on user-defined annual growth and volatility, and calculates compound staking rewards over time. The results are visualized with Matplotlib, showing both the simulated crypto price and portfolio value growth across the selected investment horizon.



import requests
import json
import matplotlib.pyplot as plt
import numpy as np
from datetime import datetime, timedelta

class CryptoStakingCalculator:
    def __init__(self):
        self.crypto_symbols = {
            'bitcoin': 'BTC',
            'ethereum': 'ETH',
            'cardano': 'ADA',
            'polkadot': 'DOT',
            'solana': 'SOL',
            'avalanche': 'AVAX',
            'cosmos': 'ATOM',
            'tezos': 'XTZ',
            'algorand': 'ALGO',
            'chainlink': 'LINK'
        }
    
    def get_crypto_price(self, crypto_name):
        """Fetch current crypto price from CoinGecko API"""
        try:
            url = f"https://api.coingecko.com/api/v3/simple/price?ids={crypto_name.lower()}&vs_currencies=usd"
            response = requests.get(url, timeout=10)
            data = response.json()
            return data[crypto_name.lower()]['usd']
        except Exception as e:
            print(f"Error fetching price for {crypto_name}: {e}")
            return None
    
    def simulate_crypto_growth(self, initial_price, years, annual_growth_rate=0.25, volatility=0.6):
        """Simulate crypto price growth with volatility"""
        days = years * 365
        prices = [initial_price]
        
        # Daily growth rate with volatility
        daily_growth = (1 + annual_growth_rate) ** (1/365) - 1
        
        for day in range(1, days + 1):
            # Add some randomness to simulate crypto volatility
            random_factor = np.random.normal(1, volatility/365)
            daily_change = daily_growth * random_factor
            new_price = prices[-1] * (1 + daily_change)
            prices.append(max(new_price, 0.01))  # Prevent negative prices
        
        return prices
    
    def calculate_staking_rewards(self, initial_investment, apy, years, crypto_prices):
        """Calculate compound staking rewards over time"""
        days = len(crypto_prices) - 1
        daily_apy = (1 + apy) ** (1/365) - 1
        
        portfolio_values = []
        token_amounts = initial_investment / crypto_prices[0]
        
        for day in range(days + 1):
            if day > 0:
                # Add daily staking rewards (compounds)
                token_amounts *= (1 + daily_apy)
            
            # Calculate portfolio value at current price
            portfolio_value = token_amounts * crypto_prices[day]
            portfolio_values.append(portfolio_value)
        
        return portfolio_values, token_amounts
    
    def display_available_cryptos(self):
        """Display available cryptocurrencies"""
        print("\n🚀 Available Cryptocurrencies:")
        print("-" * 40)
        for name, symbol in self.crypto_symbols.items():
            print(f"• {name.title()} ({symbol})")
        print("-" * 40)
    
    def get_crypto_by_symbol(self, symbol):
        """Get crypto name by symbol"""
        symbol = symbol.upper()
        for name, sym in self.crypto_symbols.items():
            if sym == symbol:
                return name
        return None
    
    def run_simulation(self):
        """Main simulation runner"""
        print("💰 CRYPTO STAKING COMPOUND INTEREST CALCULATOR 💰")
        print("=" * 55)
        
        # Display available cryptos
        self.display_available_cryptos()
        
        # Get user inputs
        while True:
            crypto_choice = input("\nEnter your crypto choice (e.g., bitcoin, ethereum, BTC, ETH): ").strip()
            # Check if it's a symbol first
            if crypto_choice.upper() in [sym for sym in self.crypto_symbols.values()]:
                crypto_choice = self.get_crypto_by_symbol(crypto_choice.upper())
                break
            # Check if it's a name
            elif crypto_choice.lower() in self.crypto_symbols:
                crypto_choice = crypto_choice.lower()
                break
            print("❌ Invalid choice. Please pick from the list above.")
        
        print(f"\n🔍 Fetching current price for {crypto_choice.title()}...")
        current_price = self.get_crypto_price(crypto_choice)
        
        if not current_price:
            print("❌ Could not fetch price. Using example price of $100")
            current_price = 100
        else:
            print(f"💵 Current {self.crypto_symbols[crypto_choice]} Price: ${current_price:,.2f}")
        
        # Get investment amount
        while True:
            try:
                initial_investment = float(input("\n💸 Enter your initial investment amount ($): $"))
                if initial_investment > 0:
                    break
                print("❌ Please enter a positive amount.")
            except ValueError:
                print("❌ Please enter a valid number.")
        
        # Get APY
        while True:
            try:
                apy = float(input("📈 Enter the staking APY (e.g., 8.5 for 8.5%): ")) / 100
                if 0 <= apy <= 1:
                    break
                print("❌ Please enter a reasonable APY between 0-100%.")
            except ValueError:
                print("❌ Please enter a valid number.")
        
        # Get expected annual growth rate
        while True:
            try:
                annual_growth_rate = float(input("📊 Enter your expected annual growth rate for the coin (e.g., 25 for 25%): ")) / 100
                if -0.9 <= annual_growth_rate <= 10:  # Allow for some negative growth but cap at 1000%
                    break
                print("❌ Please enter a reasonable growth rate between -90% and 1000%.")
            except ValueError:
                print("❌ Please enter a valid number.")
        
        # Get simulation years
        while True:
            try:
                years = int(input("⏰ Enter number of years to simulate: "))
                if 1 <= years <= 50:
                    break
                print("❌ Please enter years between 1-50.")
            except ValueError:
                print("❌ Please enter a valid number.")
        
        print(f"\n🎯 Running {years}-year simulation...")
        print(f"📊 Using your expected {annual_growth_rate*100:.1f}% annual growth rate...")
        print("⚡ Simulating crypto price movements...")
        
        # Run simulation
        crypto_prices = self.simulate_crypto_growth(current_price, years, annual_growth_rate)
        portfolio_values, final_tokens = self.calculate_staking_rewards(
            initial_investment, apy, years, crypto_prices
        )
        
        # Calculate results
        final_crypto_price = crypto_prices[-1]
        final_portfolio_value = portfolio_values[-1]
        total_return = final_portfolio_value - initial_investment
        roi_percentage = (total_return / initial_investment) * 100
        
        # Display results
        print("\n" + "=" * 55)
        print("📊 SIMULATION RESULTS")
        print("=" * 55)
        print(f"🏁 Final {self.crypto_symbols[crypto_choice]} Price: ${final_crypto_price:,.2f}")
        print(f"🪙 Total Tokens Accumulated: {final_tokens:,.4f} {self.crypto_symbols[crypto_choice]}")
        print(f"💰 Initial Investment: ${initial_investment:,.2f}")
        print(f"🚀 Final Portfolio Value: ${final_portfolio_value:,.2f}")
        print(f"💸 Total Profit: ${total_return:,.2f}")
        print(f"📈 Total ROI: {roi_percentage:,.1f}%")
        print(f"📅 Time Period: {years} years")
        print(f"🎯 Staking APY: {apy*100:.1f}%")
        print(f"📊 Expected Annual Growth: {annual_growth_rate*100:.1f}%")
        
        # Create visualization
        self.plot_results(years, crypto_prices, portfolio_values, 
                         initial_investment, crypto_choice)
        
        return {
            'crypto': crypto_choice,
            'initial_investment': initial_investment,
            'final_value': final_portfolio_value,
            'total_return': total_return,
            'roi_percentage': roi_percentage,
            'years': years,
            'apy': apy,
            'annual_growth_rate': annual_growth_rate
        }
    
    def plot_results(self, years, crypto_prices, portfolio_values, initial_investment, crypto_name):
        """Create visualization of results"""
        days = np.arange(len(crypto_prices))
        
        fig, (ax1, ax2) = plt.subplots(2, 1, figsize=(12, 10))
        
        # Plot 1: Crypto Price Over Time
        ax1.plot(days/365, crypto_prices, 'b-', linewidth=2, alpha=0.8)
        ax1.set_title(f'{crypto_name.title()} Price Simulation Over {years} Years', 
                     fontsize=14, fontweight='bold')
        ax1.set_xlabel('Years')
        ax1.set_ylabel('Price ($)')
        ax1.grid(True, alpha=0.3)
        ax1.set_xlim(0, years)
        
        # Plot 2: Portfolio Value Over Time
        ax2.plot(days/365, portfolio_values, 'g-', linewidth=2, alpha=0.8, label='Staking Portfolio')
        ax2.axhline(y=initial_investment, color='r', linestyle='--', alpha=0.7, label='Initial Investment')
        ax2.set_title(f'Staking Portfolio Growth (APY Included)', 
                     fontsize=14, fontweight='bold')
        ax2.set_xlabel('Years')
        ax2.set_ylabel('Portfolio Value ($)')
        ax2.legend()
        ax2.grid(True, alpha=0.3)
        ax2.set_xlim(0, years)
        
        plt.tight_layout()
        plt.show()

# Run the calculator
if __name__ == "__main__":
    calculator = CryptoStakingCalculator()
    results = calculator.run_simulation(
