---
title: "MQL5 で Donchian ブレイクアウト + ATR トレーリングを書く(実ティック9.4年の検証つき)"
emoji: "📈"
type: "tech"
topics: ["mql5", "metatrader5", "fx", "自動売買", "アルゴリズム"]
published: true
---

## この記事でやること
- MQL5 で「直近 N 本の高値/安値ブレイクで入り、ATR でストップを追従させる」EA の最小実装
- MT5 ストラテジーテスターの「リアルティック」で USDJPY H1 を 9.4 年検証した結果と、数字の読み方

結果(配布版=フィルタ込みの完成版の実測・2017-01〜2026-06・リスク 0.5%/回。記事の最小コードそのものの数値ではない): PF 1.50 / 勝率 34.5% / 最大 DD 10.8% / 631 取引 / 年率 約 10.9%
勝率は 3 割台ですが、損小利大で成り立つ型です。

## 1. 入力と初期化
```mql5
#include <Trade/Trade.mqh>
input int    InpDonchian = 20;     // ブレイク判定の本数
input int    InpAtrPeriod = 14;
input double InpAtrStop  = 2.0;    // 初期ストップ = ATR × 2
input double InpAtrTrail = 3.0;    // 追従幅   = ATR × 3
input double InpRiskPct  = 0.5;    // 1 トレードの許容損失(残高 %)
CTrade trade; int hAtr;

int OnInit(){ hAtr = iATR(_Symbol, PERIOD_CURRENT, InpAtrPeriod); return hAtr==INVALID_HANDLE ? INIT_FAILED : INIT_SUCCEEDED; }
```

## 2. 新しい足でだけ判定する
ティック毎に判定すると BT と実運用がずれます。確定足だけを見ます。
```mql5
bool NewBar(){ static datetime last=0; datetime t=iTime(_Symbol,PERIOD_CURRENT,0); if(t==last) return false; last=t; return true; }
double Atr(){ double b[1]; return CopyBuffer(hAtr,0,1,1,b)==1 ? b[0] : 0; }
```

## 3. エントリー(1 本前までのチャネルを使う)
`iHighest` の開始位置を 2 にするのが要点。確定足 1 本目を含めると「自分自身を超えたか」を見ることになりブレイクになりません。
```mql5
void TryEntry(){
  if(PositionSelect(_Symbol)) return;
  double hi = iHigh(_Symbol,PERIOD_CURRENT, iHighest(_Symbol,PERIOD_CURRENT,MODE_HIGH,InpDonchian,2));
  double lo = iLow (_Symbol,PERIOD_CURRENT, iLowest (_Symbol,PERIOD_CURRENT,MODE_LOW ,InpDonchian,2));
  double c1 = iClose(_Symbol,PERIOD_CURRENT,1), atr=Atr(); if(atr<=0) return;
  double lots = Lots(atr*InpAtrStop);
  if(c1>hi) trade.Buy (lots,_Symbol,0, SymbolInfoDouble(_Symbol,SYMBOL_ASK)-atr*InpAtrStop);
  if(c1<lo) trade.Sell(lots,_Symbol,0, SymbolInfoDouble(_Symbol,SYMBOL_BID)+atr*InpAtrStop);
}
```

## 4. 残高 % からロットを決める
```mql5
double Lots(double stopDist){
  double tv=SymbolInfoDouble(_Symbol,SYMBOL_TRADE_TICK_VALUE), ts=SymbolInfoDouble(_Symbol,SYMBOL_TRADE_TICK_SIZE);
  double step=SymbolInfoDouble(_Symbol,SYMBOL_VOLUME_STEP), mn=SymbolInfoDouble(_Symbol,SYMBOL_VOLUME_MIN), mx=SymbolInfoDouble(_Symbol,SYMBOL_VOLUME_MAX);
  double risk=AccountInfoDouble(ACCOUNT_BALANCE)*InpRiskPct/100.0;
  double lots=risk/(stopDist/ts*tv); lots=MathFloor(lots/step)*step;
  return MathMax(mn,MathMin(mx,lots));
}
```

## 5. ATR トレーリング(ストップは有利な方向にしか動かさない)
```mql5
void Trail(){
  if(!PositionSelect(_Symbol)) return;
  double atr=Atr(), sl=PositionGetDouble(POSITION_SL), tp=PositionGetDouble(POSITION_TP);
  long type=PositionGetInteger(POSITION_TYPE);
  if(type==POSITION_TYPE_BUY){ double n=SymbolInfoDouble(_Symbol,SYMBOL_BID)-atr*InpAtrTrail; if(n>sl) trade.PositionModify(_Symbol,NormalizeDouble(n,_Digits),tp); }
  else { double n=SymbolInfoDouble(_Symbol,SYMBOL_ASK)+atr*InpAtrTrail; if(sl==0||n<sl) trade.PositionModify(_Symbol,NormalizeDouble(n,_Digits),tp); }
}
void OnTick(){ if(!NewBar()) return; Trail(); TryEntry(); }
```

## 6. 検証のしかたと数字の読み方
- モデルは「リアルティックに基づいたすべてのティック」。OHLC モデルは ATR トレールの約定を楽観的に見積もります。
- 9.4 年・631 取引。**取引数が 100 未満の検証は PF が良くても判断材料にしない**、が筆者の基準です。
- 勝率 34.5% なので 5〜8 連敗は普通に起きます。最大 DD 10.8% は既定のリスク 0.5%/回の場合(1% にすると DD はおよそ倍)。
- パラメータ最適化は前半期間だけで行い、後半はそのまま流して崩れないかを見ます。

## 7. 実運用で気をつけた点
- 週明けの窓開け: 初期ストップを飛び越える。リスク % は窓を見込んで控えめに。
- スプレッド拡大時(早朝)の約定: 入口に最大スプレッド条件を足すと安定します。
- ブローカーの最小ストップ距離(`SYMBOL_TRADE_STOPS_LEVEL`)未満の修正は弾かれるので、トレール前に確認。

## まとめ
単純な型でも「確定足で判定」「チャネルは 1 本ずらす」「残高 % ロット」「片方向トレール」の4点を守ると、BT と実運用の差が小さくなります。
完成版(パラメータ・フィルタ込み)は無料で配布しています: https://fxea365.com/ea/donchian-engine-free
