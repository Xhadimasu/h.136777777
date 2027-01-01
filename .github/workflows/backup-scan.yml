#!/usr/bin/env python3
"""Best-effort GitHub Actions backup scanner. Public Binance Spot market data only."""
import json, time, math, urllib.request, urllib.parse, os
from datetime import datetime, timezone
BASE = "https://api.binance.com"
OUT = "data/signals.json"
TOP_N = 20
MIN_SCORE = 65
def get(path, params=None):
url = BASE + path
if params: url += "?" + urllib.parse.urlencode(params)
req = urllib.request.Request(url, headers={"User-Agent":"HADI-Early-Move-Detector/1.0"})
with urllib.request.urlopen(req, timeout=15) as r:
return json.loads(r.read().decode())
def ema(values, period):
k=2/(period+1); out=values[0]
for x in values[1:]: out=x*k+out*(1-k)
return out
def rsi(values, period=14):
dif=[values[i]-values[i-1] for i in range(1,len(values))]
gains=[max(x,0) for x in dif[-period:]]
losses=[max(-x,0) for x in dif[-period:]]
ag=sum(gains)/period; al=sum(losses)/period
if al==0: return 100.0
return 100-100/(1+ag/al)
def analyze(symbol):
rows=get("/api/v3/klines",{"symbol":symbol,"interval":"5m","limit":80})
# discard currently open candle
rows=rows[:-1]
if len(rows)<55: return None
closes=[float(x[4]) for x in rows]
highs=[float(x[2]) for x in rows]
lows=[float(x[3]) for x in rows]
vols=[float(x[5]) for x in rows]
price=closes[-1]; e9=ema(closes[-50:],9); e21=ema(closes[-50:],21); e50=ema(closes[-55:],50)
rv=vols[-1]/max(sum(vols[-21:-1])/20,1e-12)
mom=(price/closes[-4]-1)*100
atr=sum(highs[i]-lows[i] for i in range(-14,0))/14
rr=rsi(closes)
long=0; short=0
long += 22 if e9>e21 else 0
long += 18 if e21>e50 else 0
long += 15 if price>e9 else 0
long += 15 if 50<=rr<=70 else 0
long += 15 if rv>=1.35 else 0
long += 15 if mom>0.25 else 0
short += 22 if e9<e21 else 0
short += 18 if e21<e50 else 0
short += 15 if price<e9 else 0
short += 15 if 30<=rr<=50 else 0
short += 15 if rv>=1.35 else 0
short += 15 if mom<-0.25 else 0
side="LONG" if long>=short else "SHORT"; score=max(long,short)
if score<MIN_SCORE: return None
risk=max(atr*1.5,price*0.003)
if side=="LONG":
stop=price-risk; tps=[price+risk,price+2*risk,price+3*risk]
else:
stop=price+risk; tps=[price-risk,price-2*risk,price-3*risk]
return {"symbol":symbol,"side":side,"score":score,"stage":"EARLY_WARNING" if score<80 else "ENTRY_CONFIRMATION",
"entry":price,"stop":stop,"tp1":tps[0],"tp2":tps[1],"tp3":tps[2],"rsi":round(rr,2),
"relative_volume":round(rv,2),"created_at":datetime.now(timezone.utc).isoformat()}
def main():
tickers=get("/api/v3/ticker/24hr")
eligible=[x for x in tickers if x["symbol"].endswith("USDT") and not any(k in x["symbol"] for k in ("UPUSDT","DOWNUSDT","BULLUSDT","BEARUSDT"))]
eligible.sort(key=lambda x:float(x.get("quoteVolume",0)),reverse=True)
symbols=[x["symbol"] for x in eligible[:TOP_N]]
if any(x["symbol"]=="HOMEUSDT" for x in eligible): symbols.append("HOMEUSDT")
found=[]
for symbol in dict.fromkeys(symbols):
try:
item=analyze(symbol)
if item: found.append(item)
except Exception as e:
print("skip",symbol,str(e)[:160])
time.sleep(0.12)
found.sort(key=lambda x:x["score"],reverse=True)
os.makedirs("data",exist_ok=True)
payload={"ok":True,"source":"github-actions-binance-spot","generated_at":datetime.now(timezone.utc).isoformat(),
"lastScan":datetime.now(timezone.utc).isoformat(),"signals":found}
with open(OUT,"w",encoding="utf-8") as f: json.dump(payload,f,ensure_ascii=False,indent=2)
print("Wrote",len(found),"signals to",OUT)
if __name__=="__main__": main()
