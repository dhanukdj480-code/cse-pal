# cse-pal
CSE PAL - Professional Financial Analysis Platform
<!DOCTYPE html>
<html lang="si">
<head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>CSE PAL | Professional Financial Analysis</title>
<style>
:root{--bg:#07111f;--panel:#101f32;--panel2:#152941;--line:#263d57;--text:#edf5ff;--muted:#9db0c8;--green:#42d6a4;--blue:#69aefc;--red:#ff7b83;--gold:#f4c96b}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 80% 0%,#142d48 0,transparent 35%),var(--bg);color:var(--text);font:15px Arial,sans-serif}
header{position:sticky;top:0;z-index:5;background:#091727ed;border-bottom:1px solid var(--line);padding:14px 4%;display:flex;justify-content:space-between;align-items:center;gap:12px}
.logo{font-size:23px;font-weight:900;color:var(--green);letter-spacing:1px}.logo span{color:#fff}nav{display:flex;gap:5px;flex-wrap:wrap}
button,select,input{font:inherit}nav button,.tab{background:transparent;border:0;color:var(--muted);padding:10px 12px;border-radius:8px;cursor:pointer}nav button.active,nav button:hover,.tab.active{background:var(--panel2);color:var(--green)}
main{max-width:1450px;margin:auto;padding:24px 4%}.hero{padding:30px 4%;background:linear-gradient(115deg,#173957,#10223a 65%,#132b42);border-bottom:1px solid var(--line)}
.kicker{color:var(--green);font-size:11px;letter-spacing:2px;font-weight:bold}.hero h1{font-size:clamp(28px,4vw,44px);margin:12px 0}.hero p{max-width:760px;color:#c0d0e2;line-height:1.7}
h2{font-size:21px;margin:0 0 15px}h3{font-size:15px;margin:0 0 10px;color:var(--green)}p{line-height:1.55}.muted,.small{color:var(--muted)}.small{font-size:12px}
.page{display:none}.page.active{display:block}.section{margin:24px 0}.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(175px,1fr));gap:13px}
.card{background:linear-gradient(145deg,var(--panel),#0d1b2c);border:1px solid var(--line);border-radius:14px;padding:17px;min-width:0}.metric{font-size:26px;font-weight:800;margin:8px 0;color:var(--green)}
.label{font-size:12px;color:var(--muted)}.positive{color:var(--green)}.negative{color:var(--red)}.toolbar{display:flex;gap:9px;flex-wrap:wrap;align-items:center;margin:12px 0}
select,input{background:#091827;color:var(--text);border:1px solid var(--line);border-radius:9px;padding:11px;min-width:170px}
.pill{display:inline-block;border:1px solid var(--line);border-radius:30px;padding:5px 9px;font-size:11px;color:var(--muted)}
.price-card{background:linear-gradient(120deg,#153d42,#10263a);border:1px solid #28675d}.price{font-size:40px;font-weight:900;margin:8px 0;color:var(--green)}
.notice{background:#302a1b;border:1px solid #65552c;color:#f5dda0;padding:13px 15px;border-radius:10px;font-size:12px;line-height:1.6}.info{background:#102b42;border:1px solid #285273;color:#c9e4ff;padding:13px 15px;border-radius:10px;font-size:12px;line-height:1.6}
.tabs{display:flex;gap:4px;flex-wrap:wrap;border-bottom:1px solid var(--line);margin-bottom:16px}.tab{font-size:13px}
.tablewrap{overflow-x:auto;border:1px solid var(--line);border-radius:11px}table{width:100%;border-collapse:collapse;min-width:560px;font-size:13px}th,td{padding:12px 11px;text-align:right;border-bottom:1px solid var(--line);white-space:nowrap}th:first-child,td:first-child{text-align:left}th{color:var(--green);background:#14283e}tr:last-child td{border-bottom:0}
.chart{width:100%;height:auto;display:block}.chartbox{background:#0a1929;border:1px solid var(--line);border-radius:12px;padding:14px;overflow:hidden}.two{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:14px}
.ratio{background:#0d1d30;border:1px solid var(--line);border-radius:11px;padding:14px}.ratio b{font-size:19px;color:var(--green)}.ratio p{font-size:12px;color:var(--muted);margin:7px 0 0}
ul.clean{padding-left:18px;color:#c7d5e5;line-height:1.8}footer{text-align:center;color:var(--muted);padding:25px;border-top:1px solid var(--line);font-size:12px}
@media(max-width:700px){header{align-items:flex-start;flex-direction:column}nav{width:100%}nav button{padding:8px;font-size:12px}main{padding:18px 4%}.hero{padding:25px 4%}.price{font-size:34px}.metric{font-size:23px}}
</style></head>
<body>
<header><div class="logo">CSE <span>PAL</span></div><nav>
<button class="active" onclick="page('overview',this)">Overview</button><button onclick="page('profile',this)">Company Profile</button><button onclick="page('financials',this)">Financials</button><button onclick="page('ratios',this)">Ratios</button><button onclick="page('valuation',this)">Valuation</button>
</nav></header>
<section class="hero"><div class="kicker">COLOMBO STOCK EXCHANGE · SRI LANKA</div><h1>Research a business.<br>Understand its value.</h1><p>සමාගමක ව්‍යාපාරය, මූල්‍ය ප්‍රතිඵල, වර්ධනය, අවදානම් සහ කොටස් මිල එකම තැනකින් විශ්ලේෂණය කරන්න.</p></section>
<main>
<div class="toolbar"><label class="small" for="company">සමාගම තෝරන්න</label><select id="company" onchange="selectCompany()"><option value="LMF">LMF · Lanka Milk Foods (CWE) PLC</option></select><span class="pill">LMF profile added · More companies to follow</span></div>
<div id="overview" class="page active">
<div class="section"><div class="kicker">COMPANY SNAPSHOT · LMF.N0000</div><h2>Lanka Milk Foods (CWE) PLC</h2><p class="muted">Food, Beverage & Tobacco · Main Board · Sri Lanka</p></div>
<div class="notice section"><b>දත්ත තත්ත්වය:</b> කොටස් මිල 2026 දෙසැම්බර් 24 අවසන් මිලයි. 27 දෙසැම්බර් ඉරිදා බැවින් අද නව ගනුදෙනු මිලක් නැත. මූල්‍ය දත්ත 2025/26 වාර්ෂික වාර්තාව සහ 2026 සැප්තැම්බර් අතුරු වාර්තාවෙන්. මෙය තවම live price feed එකකට සම්බන්ධ කර නැත.</div>
<div class="grid section">
<div class="card price-card"><div class="label">LAST TRADED PRICE · 24 DEC 2026</div><div class="price">Rs. 83.90</div><span class="pill">−0.24% on last session</span><p class="small">Last close · market quote reference</p></div>
<div class="card"><div class="label">MARKET CAPITALISATION</div><div class="metric">Rs. 33.56 Bn</div><p class="small">Approx. · 399.98 million shares</p></div>
<div class="card"><div class="label">52-WEEK RANGE</div><div class="metric">64.90–97.70</div><p class="small">Sri Lankan rupees per share</p></div>
<div class="card"><div class="label">FY2025/26 EPS</div><div class="metric">Rs. 6.55</div><p class="small">Group basic earnings per share</p></div>
<div class="card"><div class="label">FY2025/26 NET ASSETS / SHARE</div><div class="metric">Rs. 95.39</div><p class="small">Annual report figure</p></div>
</div>
<div class="section"><h2>FY2025/26 · මූල්‍ය කාර්යසාධනය</h2><div class="grid">
<div class="card"><div class="label">GROUP REVENUE</div><div class="metric">20,827 Mn</div><span class="positive small">↑ 9.9% year-on-year</span></div>
<div class="card"><div class="label">GROSS PROFIT</div><div class="metric">3,373 Mn</div><span class="positive small">↑ 19.2% year-on-year</span></div>
<div class="card"><div class="label">PROFIT AFTER TAX</div><div class="metric">2,621 Mn</div><span class="positive small">↑ 160.8% year-on-year</span></div>
<div class="card"><div class="label">TOTAL ASSETS</div><div class="metric">46,825 Mn</div><span class="positive small">↑ 22.3% year-on-year</span></div>
</div></div>
<div class="two section">
<div class="chartbox"><h3>Revenue growth · 5 years</h3><svg id="revenueChart" class="chart" viewBox="0 0 620 260"></svg><p class="small">Group revenue · Rs. million</p></div>
<div class="chartbox"><h3>Profit after tax · 5 years</h3><svg id="profitChart" class="chart" viewBox="0 0 620 260"></svg><p class="small">Group PAT · Rs. million</p></div>
</div>
<div class="section"><h2>අලුත්ම කාර්තුමය තොරතුරු · මාස 6</h2><div class="info">2026 අප්‍රේල් 1 සිට සැප්තැම්බර් 30 දක්වා · Group · Unaudited interim financial statements</div><div class="grid section">
<div class="card"><div class="label">REVENUE</div><div class="metric">Rs. 12,665.5 Mn</div><span class="positive small">+25.6% vs prior period</span></div>
<div class="card"><div class="label">PROFIT AFTER TAX</div><div class="metric">Rs. 1,395.1 Mn</div><span class="positive small">+17.6% vs prior period</span></div>
<div class="card"><div class="label">EPS · SIX MONTHS</div><div class="metric">Rs. 3.49</div><span class="positive small">Prior period Rs. 2.97</span></div>
</div></div>
<div class="small">Sources: <a href="https://cdn.cse.lk/cmt/upload_report_file/486_1786097741071.pdf" target="_blank" rel="noopener">LMF Annual Report 2025/26</a> · <a href="https://cdn.cse.lk/cmt/upload_report_file/486_1794217001053.pdf" target="_blank" rel="noopener">Interim Financial Statements to 30 Sep 2026</a> · <a href="https://srilankaninvestor.lk/stocks/LMF.N0000" target="_blank" rel="noopener">Market price reference</a></div>
</div>
<div id="profile" class="page">
<div class="section"><div class="kicker">BUSINESS PROFILE</div><h2>Lanka Milk Foods (CWE) PLC</h2><p class="muted">LMF.N0000 · ISIN LK0112N00009</p></div>
<div class="two section"><div class="card"><h3>සමාගමේ හැඳින්වීම</h3><p>Lanka Milk Foods සමූහය කිරිපිටි, දියර කිරි, කිරි ආශ්‍රිත නිෂ්පාදන, පළතුරු බීම නිෂ්පාදනය, ඇසුරුම් කිරීම, අලෙවිකරණය සහ බෙදාහැරීමේ ව්‍යාපාරවල නිරත වේ. ගව හා එළු පාලනය ද සමූහයේ ක්‍රියාකාරකම්වලට අයත් වේ.</p><p class="small">Founded: 12 November 1981 · Listed on CSE: 1983</p></div>
<div class="card"><h3>ප්‍රධාන වෙළෙඳ නාම</h3><ul class="clean"><li>Lakspray</li><li>Ambewela</li><li>Daily</li><li>My Juicee</li><li>Suddhi</li></ul></div></div>
<div class="section"><h2>Group structure · ව්‍යාපාරික සමූහය</h2><div class="grid">
<div class="card"><h3>Parent company</h3><b>Lanka Milk Foods (CWE) PLC</b></div><div class="card"><h3>Subsidiary</h3><b>Lanka Dairies Ltd</b><p class="small">100% owned</p></div><div class="card"><h3>Subsidiary</h3><b>Indo Lanka Exports (Pvt) Ltd</b><p class="small">51% owned · not in operation</p></div><div class="card"><h3>Under Lanka Dairies</h3><b>Ambewela Products · Ambewela Livestock · Pattipola Livestock · United Dairies Lanka</b><p class="small">100% owned by Lanka Dairies Ltd each</p></div>
</div></div>
<div class="section"><h2>ව්‍යාපාරයේ ප්‍රධාන කරුණු</h2><div class="grid">
<div class="card"><div class="label">MILK PRODUCTION</div><div class="metric">22.8 Mn L</div><p class="small">FY2025/26 farm milk production</p></div>
<div class="card"><div class="label">TOTAL CATTLE</div><div class="metric">4,616</div><p class="small">As at 31 March 2026</p></div>
<div class="card"><div class="label">EMPLOYEES</div><div class="metric">836</div><p class="small">Group workforce in annual report</p></div>
</div></div>
<div class="info">Company profile and group structure are summarised from the company's FY2025/26 annual report.</div>
</div>
<div id="financials" class="page">
<h2>Financial statements · Group</h2><p class="muted">රු. මිලියන · Annual report figures. මෙම වගුවේ තෝරාගත් ප්‍රධාන දත්ත පමණක් ඇත.</p>
<div class="tabs"><button class="tab active" onclick="finTab('annual',this)">5-year summary</button><button class="tab" onclick="finTab('interim',this)">Latest interim</button></div>
<div id="annual" class="finpanel"><div class="tablewrap"><table><thead><tr><th>Financial year</th><th>Revenue</th><th>Gross profit</th><th>Profit after tax</th><th>Total assets</th><th>Total equity</th><th>EPS (Rs.)</th><th>DPS (Rs.)</th></tr></thead><tbody>
<tr><td>2021/22</td><td>9,772</td><td>1,460</td><td>1,065</td><td>16,734</td><td>11,433</td><td>2.66</td><td>0.75</td></tr>
<tr><td>2022/23</td><td>14,172</td><td>1,779</td><td>1,189</td><td>21,126</td><td>14,704</td><td>2.97</td><td>0.50</td></tr>
<tr><td>2023/24</td><td>16,704</td><td>2,664</td><td>2,216</td><td>29,772</td><td>21,806</td><td>5.54</td><td>0.63</td></tr>
<tr><td>2024/25</td><td>18,947</td><td>2,829</td><td>1,005</td><td>38,276</td><td>28,905</td><td>2.51</td><td>0.63</td></tr>
<tr><td><b>2025/26</b></td><td><b>20,827</b></td><td><b>3,373</b></td><td><b>2,621</b></td><td><b>46,825</b></td><td><b>38,154</b></td><td><b>6.55</b></td><td><b>1.00</b></td></tr>
</tbody></table></div></div>
<div id="interim" class="finpanel" style="display:none"><div class="tablewrap"><table><thead><tr><th>Group item</th><th>6 months to Sep 2026</th><th>6 months to Sep 2025</th><th>Change</th></tr></thead><tbody>
<tr><td>Revenue (Rs. Mn)</td><td>12,665.5</td><td>10,084.3</td><td class="positive">+25.6%</td></tr><tr><td>Gross profit (Rs. Mn)</td><td>2,423.3</td><td>2,033.9</td><td class="positive">+19.2%</td></tr><tr><td>Operating profit (Rs. Mn)</td><td>1,428.1</td><td>1,217.8</td><td class="positive">+17.3%</td></tr><tr><td>Profit before tax (Rs. Mn)</td><td>1,712.5</td><td>1,422.1</td><td class="positive">+20.4%</td></tr><tr><td>Profit after tax (Rs. Mn)</td><td>1,395.1</td><td>1,186.1</td><td class="positive">+17.6%</td></tr><tr><td>EPS (Rs.)</td><td>3.49</td><td>2.97</td><td class="positive">+17.5%</td></tr></tbody></table></div></div>
<div class="notice section">සම්පූර්ණ Income Statement, Balance Sheet සහ Cash Flow line items තවත් පියවරකින් එක් කරමු.</div>
</div>
<div id="ratios" class="page">
<h2>Financial ratios · ගණනය කළ අගයන්</h2><p class="muted">Market multiples use the dated share price above and FY2025/26 annual report values.</p>
<div class="grid section">
<div class="ratio"><div class="label">P/E · PRICE / EPS</div><b>12.81×</b><p>83.90 ÷ FY26 EPS 6.55.</p></div>
<div class="ratio"><div class="label">P/B · PRICE / NAV</div><b>0.88×</b><p>83.90 ÷ net assets per share 95.39.</p></div>
<div class="ratio"><div class="label">EARNINGS YIELD</div><b>7.81%</b><p>FY26 EPS ÷ share price.</p></div>
<div class="ratio"><div class="label">DIVIDEND YIELD</div><b>1.19%</b><p>FY26 DPS Rs.1.00 ÷ share price.</p></div>
<div class="ratio"><div class="label">DIVIDEND PAYOUT</div><b>15.27%</b><p>DPS Rs.1.00 ÷ EPS Rs.6.55.</p></div>
<div class="ratio"><div class="label">GROSS PROFIT MARGIN</div><b>16.20%</b><p>FY26 gross profit ÷ revenue.</p></div>
<div class="ratio"><div class="label">NET PROFIT MARGIN</div><b>12.59%</b><p>FY26 profit after tax ÷ revenue.</p></div>
<div class="ratio"><div class="label">ASSET GROWTH</div><b>22.34%</b><p>FY26 total assets compared with FY25.</p></div>
<div class="ratio"><div class="label">REVENUE GROWTH</div><b>9.92%</b><p>FY26 revenue compared with FY25.</p></div>
<div class="ratio"><div class="label">PAT GROWTH</div><b>160.75%</b><p>FY26 profit after tax compared with FY25.</p></div>
</div>
<div class="info">P/E, P/B සහ yields කොටස් මිල වෙනස් වන විට වෙනස් වේ. මේවා අප ගණනය කළ අගයන් මිස CSE විසින් සෘජුව ප්‍රකාශ කළ ratios නොවේ. ROE, ROA, debt සහ liquidity ratios සඳහා අදාළ audited statement line items තහවුරු කර පසුව එකතු කරමු.</div>
</div>
<div id="valuation" class="page">
<h2>Valuation workspace</h2><div class="grid section">
<div class="card"><h3>Relative valuation</h3><p>එකම කර්මාන්තයේ සමාගම්වල P/E සහ P/B සසඳන්න.</p></div><div class="card"><h3>DCF valuation</h3><p>අනාගත free cash flow සහ discount-rate assumptions මත වටිනාකම තක්සේරු කරන්න.</p></div><div class="card"><h3>Dividend model</h3><p>අනාගත ලාභාංශ මත equity value තක්සේරු කරන්න.</p></div><div class="card"><h3>Margin of safety</h3><p>Fair value සහ වෙළෙඳපොළ මිල අතර වෙනස බලන්න.</p></div>
</div><div class="notice">සම්පූර්ණ cash-flow ඉතිහාසය, ණය, මුදල්, shares සහ පැහැදිලි assumptions නැතිව fair value එකක් පෙන්වන්නේ නැහැ. තහවුරු නොකළ target price අපි හදන්නේ නැහැ.</div></div>
</main>
<footer>CSE PAL · Professional Financial Analysis Platform<br><br>Research · Understand · Analyse · <span class="small">Historical and market data are date-stamped; this page is not a live trading feed.</span></footer>
<script>
function page(id,btn){document.querySelectorAll('.page').forEach(x=>x.classList.remove('active'));document.getElementById(id).classList.add('active');document.querySelectorAll('nav button').forEach(x=>x.classList.remove('active'));if(btn)btn.classList.add('active');window.scrollTo({top:0,behavior:'smooth'})}
function finTab(id,btn){document.querySelectorAll('.finpanel').forEach(x=>x.style.display='none');document.getElementById(id).style.display='block';document.querySelectorAll('#financials .tab').forEach(x=>x.classList.remove('active'));btn.classList.add('active')}
function selectCompany(){alert('දැනට verified data එකතු කර ඇත්තේ LMF සමාගමට පමණයි. අනෙක් සමාගම්වලටත් මේ එකම design එක යොදමු.')}
function drawBars(id,values,labels,max){const svg=document.getElementById(id),W=620,H=260,left=48,bottom=42,top=18,chartH=H-top-bottom,chartW=W-left-12;let out='';for(let i=0;i<=4;i++){let y=top+chartH*i/4,val=Math.round(max*(1-i/4));out+=\`<line x1="\${left}" y1="\${y}" x2="\${W-8}" y2="\${y}" stroke="#263d57"/><text x="5" y="\${y+4}" fill="#9db0c8" font-size="10">\${val.toLocaleString()}</text>\`}let gap=chartW/values.length,bw=gap*.48;values.forEach((v,i)=>{let h=v/max*chartH,x=left+i*gap+(gap-bw)/2,y=top+chartH-h;out+=\`<rect x="\${x}" y="\${y}" width="\${bw}" height="\${h}" rx="5" fill="#42d6a4"/><text x="\${x+bw/2}" y="\${y-7}" fill="#edf5ff" font-size="11" text-anchor="middle">\${v.toLocaleString()}</text><text x="\${x+bw/2}" y="\${H-15}" fill="#9db0c8" font-size="11" text-anchor="middle">\${labels[i]}</text>\`});svg.innerHTML=out}
drawBars('revenueChart',[9772,14172,16704,18947,20827],['21/22','22/23','23/24','24/25','25/26'],24000);
drawBars('profitChart',[1065,1189,2216,1005,2621],['21/22','22/23','23/24','24/25','25/26'],3000);
</script></body></html>
