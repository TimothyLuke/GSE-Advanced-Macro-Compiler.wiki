# Track Current Spell/Step of a Sequence
With the 3.2 build of GSE, a WeakAura can track how a sequence executes.

For those who want the things, here is a sample WA:
```
!WA:2!1z1tVTnYv8iRMMuMTP2YB8MKg0L1anizRTrCWMDlkqkwrzABTvwsHIoolkkKgsoICAOgYDMH(FffOvyrroRl5Uo3ErFck89cmqOFc8H(bih7P(MHuYXX7sarn8n)EZ8()7v6Lv4Pl9Sn28zB8K1)81d3e9KFJ3NJRmOsqLG3S5ieZVbMgkI(Uvo3lHfGzwi)xhWsstx0kMC6PiwGPBssSGKofLjIsyTsfKek3GDsR(95yXU)Rpz)V6AWZee1h2VDcHk8Qz3012zC)S44AeMFmUNdpf5JVod5R5)lC4cetyyrOeHHxF4pEKXqbJegIz87)qwXY)(4aSxw)(UNKIz7A3O9273WsaF4GYyONoKNIJJRhWnoNN5HpetfDa0KJN0Tw1oUD74w1X1kdUeV0y0jy2CyTzyaMtN22nA4OP4TlgflICOObyUXOmAHiymXpjoBaTJsdk)oq)Wmkk(LGCcQYBhXXX91QTvd7TDDqXKqQ8MdzjcKsxlngUshCO2SnkKrcoGeiIULvCckyBlo5u8kodYaBSHfOn(Ri)mdh)yeNRw5jqXGSPwo1RW5uljoH91LlxUD5NSXZgQosL5zvNTyikzasGJ8yOasg)7(ihUpCaLh7JvITgwdhVCND048)TdcXPl15BZqmS52GpZ8GiIapMPfAfpNfCcyvi(HSKS0cU6ac(1DIjdiIBnjNuUGvQuPYfeQtHqKYdZ44gkCrpnJemPvZ9680t2CWMKKZ9bJIarfBdXfjmpNQBvF)oGP7OCJ9z5htEO2pzexGtRsdJXF6yrI)H5oG7w6FozvsWz70XUoCC7OerWjKgHkpPpd8LDemKav(D5bOBRiP0jVo1CSTBok3Kbh0xi)OTLlBrtO4ZWiUIpDYXnMgaHAkeDvbEmogUMa(qfg1bjBynarOaVYgY9UHSPSLSnS82FifpGV(KqdlWmEKJt9D211INWeYgSJlYM(k2)(L)viBAS6ki5PAti0(jSCz0GbMlvqzPk(3)npEmbW1jjJ5JFW1KVS0euWFkdSsb7HoEHl(Gqxq(JljVH8Mt9HS5GKJODoIKI7D2SpvHarwQtRN8ND7hkx8nF85GxRlYdeqV9scW9K3x(Zh7dhyYaLDEb5sYkkpBxv2vp5YE57Lw5c(ujuAENQOPtYuwWEY7kVN0)4s)V(zuD9GhHIJbftG5RzQHTgxRunbF1AM6CCLrynZn2ydZhBycpK(5inF(Znxf89D7y)I9TBwZUB9ATA2D)2Bv11EvtreMQXREMVay(IlWerdU4oUmhxIl1Z6RVphRWyIyHzdabGBcEhGcHNlqxc(C96pCX99hnFU5F(sOup8OKJGneSm8Axzt)ieneh8dUFkljKH5Cv4iaAv1Ds8x9Qav12aaVN19kqubbkiZmiBOiuFRRG7se(lx6lgwKXOAzDoDmnWy2)Wp5dMwlzGhsyARmA8rZJosVt7gv)gBNUo27y3S7w17ufkSULCf5Nue(PK7fYRIZtV7pKVFsoyDo7eTtilnaE74hH9FT8bY7yi)fgZqfrcWocYaCG8tnsxs1M6qSBEdavi8)4AYF5BpFMDopL7ZEW1wq(71LnGKCvU(Su)xCfk3(dPa914iHQWcos(WF7kYLNc9juL4vfzPbV5oPve4JfD5riid9v5fikLEpnr9R8QcD5flKngnFVv)v00fFp2VOY855uN3ZQ6(UTsxwte6WNOkZ4RBqzvf(8D5xe5yCExR)208QOFtH4CMEFvzgs)tKUJ1n9WUarRMTAAlxMbkLcZynq)zDUkpQqdOI0f3Mro18fzOavDAtx3lP4ZUPPAAhb9doGHshEqXICb4qcN4btzuOZV3OiPlvVztiyYQLRBR901C)EmH05MWPZLlv)T7vOUV6scHAx98iT23Tr9M2)3PHXjhTnd)TzyQ)jT)rpzJN(SCvxTXzQxBv0cP8q1xkUN6Ljej0wqBmyYKXkY5dJDNjQ1Z07rQpM3XV8zqL0DMrjsJCUWPp5iI)RPqiAznJD0D)TulJ0eAqGnxsFBw5db4fHjHrI3kFuF5AQ5mKRREpwvY2xNI2t(RvugPlShd5f9KpwriDrGs1IMm6EorohPIsE7hUdHgj)szx5RE4eWq7JZZ57nunBxyJKWiRttsgusElizYqEBd5pfgbAUol)DtE0(TE8bzp6lp4eR0pEwtlvy2weoc88brYDllTlMfGvmlGCNY62r1kyasKDGWZEY6YVwPFfJ2gjDmyeQAEcix86gV71yyod1SychLtlsEGXWzxAKCv5nRC4)5v))d
```

Essentially, the update to GSE tells WA about a new event: GSE_SEQUENCE_ICON_UPDATE. This fires every time you click your sequence, and the payload for that is a name, a subset of the WoW SpellInfo table.

To use this with a TSU trigger: 
```
function(allstates, event,sourceName, spellinfo, ... )
    if event == "GSE_SEQUENCE_ICON_UPDATE" then
        
        if sourceName and spellinfo then
            
            --Use the arguments for this event
            allstates[sourceName] = {
                show = true,
                changed = true,
                progressType = "static",
                name = sourceName,
                icon = spellinfo.iconID
                
            }
            return true
        end
    end
end
```

This shows the name of the GSE Sequence, but if you changed `name = sourceName` to `name = spellinfo. name would have the Spell name appear at the bottom of the icon instead.

# Monitor Mod Keys and KeyBinds
GSE has added an event to notify WeakAuras of the keyboard mods (Alt, Ctrl, Shift) that have been seen with each click. The `GSE_MODS_VISIBLE` sends through the GSESequenceName and the modlist.  The modlist is a table showing which mods have been seen.

![image](https://github.com/user-attachments/assets/4a55b3a5-7652-4b48-bb33-1230cc814f5b)

```
!WA:2!nJ5sVTX1vCCPsuh0bPf2QQQr2ojtuACICuOdLIzSRJQnhrsr6qrrpKsu2nTmZJljhPHZm6oZij6(aUcbbUaTffgOnO7ce6sxuuIUOOBIr(eCGrt)a4fDHx6vzzp37muIKIY6bSvlbe5OHN7RZV))p3lNbxCix1lgnw8OXgQXq6dPF3x5HQkAROtTDMX20ME9irIuiY7g9IB5zRTgH6AyB9sd(xA9ivBQoHkfgRZjLmnU9TvO6ILSTn9mCOBmF1QUeVmFXxp4aSxQbTO(wbFMsVgX5ufx1xHset7BAkwUUHhzlkPgoeLA6qKRrT9DcdVOXTjFZNyy5rOwkMlgmr(SwbFzWmDWbhmISRMIjjcTz4GF1h)xVdBWPkAEydCJl76Pq9eKmSm8euRIF4wxytpQrTAyFE6ZrdV8t3sNO6xTkBIqZKkxH0lKtYJnRu8PktUPRdX0mRURWJC9vjRrS8kIrBSrRkZKOyPkflLqUKKpoiQoMknjuzlLgexbzEOQzikME13UPfOeSPYflKkxU75BfofeAPyPv3MwWgx2QZKkFPuYFzWcoy19TKmTv0tl5I5MrKB4JPDbjCIPnc82cYAMkUUSRu9WuILh7Y75smRY7p4nhZq)rZwmL4C2iZiUyI9Hk(E44nVdpvjiRy6uxjYtcMfPP4cGLnuloJCQu5dt9zTWjsKj9n0B5LSAbNYoxs3VzRQSOl6rv8uISfUmL5u1v4Ekwgnuy9FCyO0WOsw2wKVKO4YcMyvZR(l8qDmbZIOclDtDjA2w6UBYIHn8WvKAOyyHTfUc8bVamn8JGRIxoCV3zlw7mcwkTmSQAtdgybv8lQAutyiT)5DhhLyEMgwykDHs5YMpfCImpi)xvGPzAPB4YGxjYgEs5sKR0dDRROBV(ndY(NDa4CWB686DevLGbPItffvvkzndfpsLgkBCkhX(gLNrds4)nOZj18D9SBWIybhDSLWR9iei2SzTwzdDV6sjW)fofM5eGVRamSa89(oNdg5FdJQg0w4SWlVz70N07gDYlcVgmg86WpOvqavQBOtKzdRoCgbiVdTQVf3z8wCH4eI1CrzVNNT1eInS1DNqmA0OJliIVmQkYJrC6PfhdfovMB(KfRSy2IzLYLAmrV6elECSxuINp1I3drzzo(xqS0fW)cK8UotxixIBMsUICQztLVsYSftG9tYje7TRNqSRatLNhx7fetJGlsrb4vGxf((WlbVXi46A1J46QFdv)xBEuFsNllNtXkXSgPuG5fDvK7pGZy7n3XPrfKuKp25C7DqMKAkAnRu102Mwh(HbMMUf(xB)TcsvTT8CozAQXTfVHVIoZwkwQeC5tpcm6dr7jRKpRARLomEA48SsfWe83Fh(7rzVVjRxy1Hhn0iSuGriceVv552y96KLFVy51abjpCH48Q7JXOo8T)STWYEeDU4(tEX9WkXZdouIMbRKFeNZ03OcUq1fRDAvtwR9wxrOlJ6eJQnrqMUeeHT1fw4dMDZ1XYxLPkoBwo8c4srGPG3Z5T37zHEtSkUHwfV6uIBDBt9MWmcWjZCn5hCcwfdiMqRGuZo7ibjeajb4cQsZxQ08ZD3XHKqkOgFYbPLKr3bKjOwcK9uW1he(qupNdMl0Opm3R32Od5zECyEOqBNnxZZ0(hlMz5EmZmJ3I4ublMucwaUbiZ9FqzyP7paCZpgzmCbWc(XWhbQ1zIRO7sCfi3(PJcvIWsNcGsOqhfWmDChc9EUZW76o3QolFRhbmBceOkceOoySd3T50AHBXouqiWXk(xRGWNZ5x8wRuB951wszHK5MewgwbAearTp5fzuKByGFsieXX4PrUUlr3hYXYwSS2Xc5s0l5ota56PY5oKdtLDtU9OSqi5I3AUKRUuZSnvtVCmoedtwmjal9HqbZ934X)DEUFBdaBE1nJ84j(q4WGikkWDLhEGpp0J1gkboRJArXqiIDxA1CfZKn9ZmFO3XWMQ8j8HYjUlE(81jgydzKeTji4Z8hC54Rlu7Za7C(F0aDyhr5s8w1MSuY8x2CXKzkZLaHYLNMBSTIsvE)H5HWAEmat5DdZdG58OQ7peo68fs5RSso9mfm2dhnYw0aXOCxCDdo0cbkc)zFWlZrm3jVD12USXO28Gvw9)VmIjo8gX)xTLidjPvdMWTDlDrTFoZnE67FNoDJm0gV1Lk3m(LsADJPsukWlVCpLI7RJKvAvoXmLKZ9SYm6Emau289q5f3fp3pB1SV)IY38I5s9(fC6aThbNCOj8ez(Ih)34pJL2h7PlS(lzi7YF1MDIvuumtGVT7kRbEX(xyvo3(IYdH38yaL52fkpawZJSp7q6NzsMopTAm(HCMt4FS7Dj)v9EGO4TYmz2K6tPR3GooJUx5oFqNvu3l34ZUdSEmqp5JIr8yytrs5RBqxQEJvK04GKXMqJiJPS93U6t40iTmFn0nm)02(PUCImh6axJ3kgG7RB8D6YnU5pJ6f7xi(gwBTZZn6BCqnN)NTXlll2jIXmByhMxPbX5cBZ5aygci2ZaTcXATOZn)cftjTa(lBZlYzuEN)0ZhPrFhYPdKkDCRTfm9(OAoyhr25S95x)Rfl8QdOlVVpIcRD6Jkb7fZepOAjZ5)9CU3(Wvi0Jj03UqBNUafBOAFMDF0RwDKlyQQBj8N7836gVv5sl(HRlT4ul0Cjw9aMKT7Qgh1cG3DId5pkEhriJeTfHmRnJo)69v7HcMIKv9jwAK2AV)4ZzTxNd5070573ZgSJkxT3eSdHhtlGW83eQU(D4Np9Yq)2aneVeWuSsaDD4CuDYi5rUsiwqcvxHLzI3A1mU6XERmxoXA0EFAk3B2UuAx9R7(PQ8GmN)bTp1ptMIgSEpX)qR9Vw6)c
```

This WA shows in real time the Mods that a GSE Sequence has seen.

![image](https://github.com/user-attachments/assets/dc299d45-3242-4de6-a181-f4c01088aac6)

# Using a WeakAura to update a Macro Icon
There is no direct link between a GSE Sequence and a WoW macro.  You can however use a WeakAura to update the icon.  This WeakAura has two triggers.  One to update the MacroIcon to the sequence button and the other to update the MacroIcon back to the ? at the end of combat.  Create this aura to load always.

Trigger 1:
- Type: Custom
- Event Type: Trigger State Updated (Advanced)
- Check on: Event(s)
- Event(s): GSE_SEQUENCE_ICON_UPDTE
- Custom Trigger
```Lua
function(allstates, event,sourceName, spellinfo, ... )
    if event == "GSE_SEQUENCE_ICON_UPDATE" then
        
        -- Update this list.  First key is the GSE Sequence, second key is the WoW Macro to update
        local SequenceList = {
            ["Pally_RET_Sod"] = "SoD_Ret"
        }
        if sourceName and spellinfo and SequenceList and SequenceList[sourceName] then
            
            local body = GetMacroBody(SequenceList[sourceName]) 
            
            if not string.find(body, spellinfo.name) then
                SetMacroSpell(SequenceList[sourceName], spellinfo.name)
            else
                SetMacroSpell(SequenceList[sourceName], "INV_MISC_QUESTIONMARK")
            end
            return true
        end
    end
end
```

Trigger 2:
- Type: Custom
- Event Type: Event
- Event(s): PLAYER_REGEN_ENABLED
- Custom Trigger
```Lua
-- Create a SetMacroIcon line for each sequence
SetMacroIcon("SoD_RET", "INV_MISC_QUESTIONMARK")
```

The WA
```
!WA:2!DE1tVTnYv8iRMUTmPP2YjUBYUDxcH0a7TocjUibylsaQOmLTsKLCiPTt2flKhsosCAO4WmCySLx0dvyXICwx2l9Ko1fON0NGc)jyGq)cuFOFaC)a0(MHsYXo1xkbI1mV5nV)8BE)l52TqI7Jk9WVS0xwOBb)c(VBTbiMxDCuhEW3T0jUuMpMzG8ETpJghpVri5OJqmFDhknKtIhJs5buwZyoHgLOX61SD7emFZ)U7T)lxb(onHY4B2ZLr8DqUH4LyByBwZJgfmSDAyyfcZleVFFg9a7yKhopd5PK0JTs4igxZGer4AUTHFsc06ZzKoDWSK7Cp2KLF)qFSBA72o9IXSnnRVD1DQBWHnwOugAT(jX4WWA(jANKK6IFloIBdCtoCuRkLTDAz7u2YXifuIBCiQhMzfH6It0SuS6UjgfYdMD1Tzy4Qw2BBwV(G0OjMG2ipAyA3OmpWLH8jPjF317NMGRt6s4bwOqsNi3kMnCmTaFLJK(yUHGyTWDuax)osecm7IwRBesr(vnsihHxYQBkaZAgGB4TK4l0S8crjjYvUCuiysYLdsWHT3MsI4g1nR6m2DYZvfAiL9S85ZVD(hu6rNcNJzrOWDbaeu6pYqrKUiooyekYdEevsqCxRepqY5h6HL8RSP6wUzbcbdZ(10VdoEb73KIyy9QWdP(EbeoEqchhxoQti(ZNWOn4ex1qgeyerJWdzk)vk0J97bqnXRdJMgpkJ7ArqSt(1sj(Jw(5n26LF1Yp6XLx2kuIIx7eiQbckI4vHyekZ1Q8612XEGe42J4ZdU2Xzcjlc8NpiZ7aT9yX1Rkwu8KJXOeSnNPIT)OX(q8H84wYOfwcgeVFsFjpsZt8eJUisK6IIn)irnXZephwEJlsziN692me9NT6)UiXpEriex3cZ1LX567e7dy8O2miUcuoIJYdXdXbO8NMb7vLNivPRDfltZgSdNMdr)NllZHCbX0M0rZaGQdSSQTXMotWRSh4C5YL3krg8D1HsNGKLloIe1MYYGangGCYy1Cf8UZ7wzib4ZMMY8WF6vgH8)JPWdN)wKO5e)0CIFN4UJ9G0BF6br2hqIX7F80TY39aX1aevtCdnXVqt8l)S7jM)D38eiyVfYfEOD3I6dz0Y9Y0Q9h6bcN2vIfZjwquq8RfFMyr3mQXfo7EYCn1DhlPPY3KVm7lUJM4wAIpzCfAxxex3uEsYGzmeFRTRx(vMwTSm3WSrR1RzxgsdwxSK4xnr3naaEoH3HZ9FANgPQVSmkmeqeoozvDLGwnrHgsoxvxvZqIERQxQuj9v00Hps7mo1F6t1lcVWTSnFXoMnQy2QwLMnATZ2Rx2XSOopahP4x(nBX9V)K4a4CsIEijHxsxVkbEw0FnUNoqdUOUmWXg)MuCKN0muHKV)57r3tFlKhJQZP6PkbotfHuiTD2TRdAq)P6F7SJLFFDXTb)UhauqHpQFXVb4OOnD9wqWAXzC(NMTcC5ZGfDeylZqg1UZPSls4Rp7QFZ5rLZHmNz6Uu)EGbTbMRCrdy7YxMaxr)YLgy1ruUEcuDoQtjOZH)Ysr)EpRLK14x5dnk5N9e1Blz(s1)hiSZjhCyc()BbxSwJDBTvn7kTGWlBNAnBSvzRNx8cAiY)C7zyEklsNZsptXt5r(R8FW3OS8bvfVrQ4)SGilVaS3RfFswxUK4p(YIVfFS42tfsaXhBXjDX(Ipxdkc89YdHIJEIO4BEUusZgzzKGgKva6pTYBHhk8IFWuGrwHy5SWrtNIxoqiIfVb0y8cYrfEl2jRjSSYXF7kIh(JN(Am0ds2VKBj1sGydvdaOITSW90641)ak34IuGjlsqCPTc18U3VFjXIJHo2YMRYEwr(V7wXf44d5TscqqXXxMv2ox8Tvev)jRaCRKjlepzWSZk(BIIN)9U(z1YpjJ6SE6L3XPz8IkIW0wuzfDpvhpJYW2tZue5qCwBW)84S2kVAI5CS6CzfEs7EIDhQg)a7aenA0SHPyrg4usEgQy0B6md5hmXdI4XZxLros)fPiFz)lDhNZ54t10yfTdGot7XqX93BYImd4TKecm)3()pqNOzOZXzMERyPFhVqTgnGyiJMoon3s12B8mtsoxXTN4PV8C6xEQAyWM74uVwdZ)14oH0dQYYs46T9p5bLw7rzET8GJHMnBeob(dgijzRM)rDnNaI3RJWjj5hj3o1tvSnB6Q8dLBZgz(w9vxd0)y3uoNg1eMnagS0qsoqjKPM7XYnRpjviVsK1jGUwqjoJS5TCdWKob8FqS8UI7lN1tSQ6V)w1CFQMNHqsW(IvKeINhOuEs7COHo6WGlsIefiEQHS)V4QAIV6EJaS3dN1tD)(YzP7uN2jqusC3ZgmaD4CX3C6maYqN1jjYP59de)HrL3OhzNNvZPkBJHGUM8Fmiq8cHLXruA3CITZl2kB2ObtM(xFnrZ8QM)vMivi)fsxX7BDGmi(hSolou4ObvYLJyHdojMr7WG3JSHx(Ip9kZj(R7lELw)PwxGWoxH3(pE5)9
```