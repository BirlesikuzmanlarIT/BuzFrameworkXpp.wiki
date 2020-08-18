```C#
public static AmountCur curAmount2CurAmount(CurrencyCode _fromCurrencyCode,
        CurrencyCode _toCurrencyCode,
        Amount _amountCur,
        TransDate _transDate = systemDateGet(),
        ExchangeRateTypeId _exchangeRateTypeId = Ledger::find(Ledger::current()).DefaultExchangeRateType)
    {
        CurrencyExchangeHelper currencyExchangeHelper;

        currencyExchangeHelper = CurrencyExchangeHelper::newExchangeDate(Ledger::current(), _transDate);
        currencyExchangeHelper.parmExchangeRateTypeRecId(_exchangeRateTypeId);
        
        return currencyExchangeHelper.calculateCurrencyToCurrencyAmounts(_fromCurrencyCode, _toCurrencyCode, _amountCur).getRoundedAmount();

    }
```