---
layout: default
title: "Pingal Metre Worksheet for Haryanvi and Hindi Verse (Free Tool)"
description: "A free browser-based worksheet for weighing Haryanvi and Hindi verse: editable laghu/guru and matra counts, yati markers, repeated-ending highlights, pronunciation overrides and CSV or printable exports. Nothing is uploaded."
permalink: /research/pingal-metre-worksheet.html
image: /og-image.jpg
last_modified_at: 2026-12-02
---

{% include profile-header.html %}

{::nomarkdown}
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "WebApplication",
  "@id": "{{ page.url | absolute_url }}#app",
  "url": "{{ page.url | absolute_url }}",
  "name": "Pingal Metre Worksheet for Haryanvi and Hindi Verse",
  "description": {{ page.description | jsonify }},
  "applicationCategory": "EducationalApplication",
  "operatingSystem": "Any device with a web browser",
  "browserRequirements": "Requires JavaScript",
  "inLanguage": ["en", "hi"],
  "isAccessibleForFree": true,
  "offers": { "@type": "Offer", "price": "0", "priceCurrency": "INR" },
  "author": { "@id": "{{ '/' | absolute_url }}#person" }
}
</script>
{:/nomarkdown}

# Pingal Metre Worksheet for Haryanvi and Hindi Verse

**पिंगल मात्रा-कार्यपत्र (हरयाणवी और हिन्दी पद्य के लिए)**

This free worksheet helps you weigh the **laghu (L = 1)** and **guru (G = 2)** value of each unit in a line of Haryanvi or Hindi verse while you compose or study it. You can correct every weight, mark a **yati** (pause), record an alternative oral reading for Haryanvi pronunciation, see repeated line-endings, and save an annotated copy as CSV or a printable page.

यह कार्यपत्र हरयाणवी और हिन्दी पंक्तियों की मात्राएँ जाँचने में सहायता करता है। यह छंद की **स्वचालित पहचान नहीं** करता: गणना केवल आरंभिक अनुमान हैं, और अंतिम निर्णय आपके उच्चारण और सुनने पर निर्भर है।

### How to use it

1. Paste or type your verse in Unicode Devanagari (one line per line), or load a short excerpt.
2. Choose **Scan verse**. Each line is split into editable units with suggested weights.
3. Correct any weight, add a yati after a unit, and type your own oral reading where Haryanvi sounds differ from the spelling.
4. Compare line totals with an optional target, then save a CSV or printable copy.

Your text stays in your browser and is never sent to the site. For the method behind this kind of analysis, see the [Pingala Shastra methodology](https://github.com/anandkumarashodhiya/anand-kumar-ashodhiya/wiki/Pingala-Shastra-Methodology-in-Haryanvi-Ragni) and the [glossary of Haryanvi prosodic terms](https://github.com/anandkumarashodhiya/anand-kumar-ashodhiya/wiki/Glossary%E2%80%90of%E2%80%90Haryanvi%E2%80%90Prosodic%E2%80%90Terms).

{::nomarkdown}
<style>
.pw-wrap{max-width:100%;font-size:15px;line-height:1.55}
.pw-wrap *{box-sizing:border-box}
.pw-card{border:1px solid #d0d7de;border-radius:8px;padding:14px;margin:14px 0;background:#fff}
.pw-card h2,.pw-card h3{margin:0 0 10px;font-size:18px}
.pw-wrap input[type=text],.pw-wrap input:not([type]),.pw-wrap input[type=number],.pw-wrap select,.pw-wrap textarea{width:100%;max-width:100%;padding:7px 9px;border:1px solid #b8c0c8;border-radius:6px;font:inherit;background:#fff;color:#111}
.pw-wrap textarea{min-height:110px;font-size:19px;line-height:1.8}
.pw-lab{display:block;margin:10px 0;font-weight:600}
.pw-lab input,.pw-lab select{margin-top:4px;font-weight:400}
.pw-small{display:block;font-size:12.5px;color:#555;font-weight:400}
.pw-row{display:flex;flex-wrap:wrap;gap:10px;align-items:flex-end;margin:8px 0}
.pw-row>*{flex:1 1 200px}
.pw-btn{display:inline-block;padding:9px 16px;border:0;border-radius:6px;background:#0b57d0;color:#fff;font:inherit;font-weight:600;cursor:pointer}
.pw-btn:hover{background:#0842a0}.pw-btn:disabled{background:#9aa5b1;cursor:not-allowed}
.pw-sm{padding:5px 10px;font-size:13px;background:#455a64}
.pw-btn.pw-alt{background:#2e7d32}
.pw-pill{display:inline-block;padding:3px 10px;border-radius:12px;background:#eceff1;color:#263238;font-size:13px;margin:2px 4px 2px 0}
.pw-ok{background:#e1f3e3;color:#1b5e20}.pw-warn{background:#fff3cd;color:#7a5500}.pw-acc{background:#e3ecff;color:#0b3a99}
.pw-verse{font-size:23px;line-height:1.9;overflow-wrap:anywhere;margin:6px 0}
.pw-scroll{overflow-x:auto;max-width:100%}
.pw-table{border-collapse:collapse;width:100%;font-size:14px}
.pw-table th,.pw-table td{border-bottom:1px solid #d9dee3;padding:8px;text-align:left;vertical-align:top}
.pw-table td:first-child{min-width:90px}.pw-table td:nth-child(2){min-width:110px}.pw-table td:nth-child(3){min-width:130px}.pw-table td:nth-child(4){min-width:220px}
.pw-unit{font-size:18px}
.pw-chk{display:block;font-weight:400;margin:3px 0}
.pw-chk input{width:auto;margin-right:6px}
.pw-banner{border-radius:6px;padding:10px 12px;margin:12px 0}
.pw-warnb{background:#fff3cd;border:1px solid #f0d27a}.pw-info{background:#e8f1ff;border:1px solid #b9d0f7}
.pw-msg{display:none;border-radius:6px;padding:9px 12px;margin:10px 0}
.pw-msg.ok{background:#e1f3e3;border:1px solid #a8d5ad}.pw-msg.err{background:#fde7e7;border:1px solid #efb1b1}
#pw-stats{display:none;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:10px;margin:10px 0}
#pw-stats div{border:1px solid #d0d7de;border-radius:8px;padding:8px 10px;background:#fafbfc}
#pw-stats b{display:block;font-size:20px}#pw-stats span{font-size:13px;color:#555}
.pw-wrap details{border:1px solid #d0d7de;border-radius:8px;padding:8px 12px;margin:14px 0;background:#fff}
.pw-wrap summary{cursor:pointer;font-weight:600;padding:4px 0}
</style>
<div class="pw-wrap" id="pw-app">
<div class="pw-banner pw-warnb" role="note"><b>Counts are hypotheses.</b> Haryanvi pronunciation, conjunct closure, schwa deletion and sung duration need your own judgement. No recording or full original collection is assumed, and a marked line is not proof of a named metre. Everything you type stays in your browser; nothing is uploaded.</div>

<section class="pw-card" aria-labelledby="pw-h1">
<h2 id="pw-h1">1 &middot; Verse &amp; source</h2>
<div class="pw-row">
<label class="pw-lab">Example excerpt (short quotations)<select id="pw-example"></select></label>
<div><button type="button" class="pw-btn pw-sm" id="pw-load">Load excerpt</button></div>
</div>
<label class="pw-lab" for="pw-text">Verse editor (Unicode Devanagari, one verse line per line)<span class="pw-small">A comma, semicolon, &#2404;, &#2405; or | proposes an editable yati. Punctuation has no weight.</span></label>
<textarea id="pw-text" lang="hi" placeholder="&#2351;&#2361;&#2366;&#2305; &#2309;&#2346;&#2344;&#2366; &#2346;&#2342; &#2354;&#2367;&#2326;&#2375;&#2306; / Type or paste your verse here"></textarea>
<label class="pw-lab">Or open a plain-text (.txt) file from your device<input type="file" id="pw-file" accept=".txt,text/plain"></label>
<label class="pw-lab">Source / edition / page<input type="text" id="pw-source"></label>
<div class="pw-banner pw-info" id="pw-guide" style="display:none"></div>
<div class="pw-row">
<label class="pw-lab">Optional line target in m&#257;tr&#257;s (0 = none)<input type="number" id="pw-target" min="0" max="999" step="1" value="0"></label>
<label class="pw-lab">End spelling: final code points<span class="pw-small">A spelling heuristic only; override each ending below.</span><input type="number" id="pw-suffix" min="1" max="12" step="1" value="2"></label>
<div><button type="button" class="pw-btn" id="pw-scan">Scan verse</button></div>
</div>
<span class="pw-small">Scanning replaces all current annotations, so export them first. The target is only a comparison and never changes your counts.</span>
</section>

<div class="pw-msg" id="pw-msg" role="status" aria-live="polite"></div>
<div class="pw-banner pw-warnb" id="pw-stale" style="display:none">The source or the verse editor has changed. The worksheet below still shows the previous scan until you choose Scan verse again.</div>
<div id="pw-stats"></div>
<div class="pw-banner pw-info" id="pw-empty">Load an excerpt or paste your verse, then choose <b>Scan verse</b>. Every generated unit and weight can be edited.</div>
<div id="pw-lines"></div>

<section class="pw-card" aria-labelledby="pw-h2">
<h2 id="pw-h2">2 &middot; Save annotated worksheet</h2>
<div class="pw-row"><div><button type="button" class="pw-btn pw-alt" id="pw-csv" disabled>Save CSV</button></div><div><button type="button" class="pw-btn pw-alt" id="pw-html" disabled>Save printable HTML</button></div></div>
<span class="pw-small">Exports capture the current annotations, source, rules, review flags and totals. They are snapshots, so export again after further edits. Open the HTML file in your browser and use Print / Save as PDF.</span>
</section>

<details>
<summary>Counting conventions &amp; limitations</summary>
<p>Aksharas here are editable orthographic consonant&ndash;vowel units, not a claim about performed syllables. Conjuncts stay joined. Long vowels provisionally receive 2, short or inherent vowels 1, anusv&#257;ra and visarga 2, and a final vir&#257;ma 0 as an independent nucleus. Chandrabindu adds no automatic weight. A short vowel before a consonant cluster may need promotion to guru; consonant closure and schwa loss are not inferred. Set an elided unit to 0 and adjust its preceding unit where appropriate. Values above 2 record explicit performance or custom decisions, not canonical laghu/guru classes.</p>
<p>Spaces in the reading override force separate tokenization. To merge phonetic units, keep one editable unit label for the reading, set the redundant units to 0, and note the decision. Yati is initialized only from written punctuation and stays a proposal. Repeated ending labels are highlighted; the default labels use Unicode code points, not acoustic or phonological analysis. The excerpts are short quotations, not full original texts or audio evidence.</p>
</details>
</div>
<script>
(function(){
"use strict";
var RE_CHUNK=/[\u0900-\u0963\u0966-\u097F\u200C\u200D]+|[|,;!?\u0964\u0965]/g;
function isIndep(c){return /[\u0904-\u0914\u0960\u0961]/.test(c);}
function isCons(c){return /[\u0915-\u0939\u0958-\u095F]/.test(c);}
function isSign(c){return /[\u0901-\u0903\u093A-\u094F\u0951-\u0957\u0962\u0963\u200C\u200D]/.test(c);}
function tokenize(text){
  var chunks=String(text).normalize('NFC').match(RE_CHUNK)||[];
  var units=[];
  chunks.forEach(function(word){
    if(/^[|,;!?\u0964\u0965]$/.test(word)){
      if(units.length&&/[|,;\u0964\u0965]/.test(word)){units[units.length-1].yati=true;}
      return;
    }
    var chars=Array.from(word),token='';
    function push(){
      if(!token){return;}
      var dead=/\u094D[\u200C\u200D]?$/.test(token);
      var long=/[\u0906\u0908\u090A\u090F\u0910\u0913\u0914\u093E\u0940\u0942\u0947\u0948\u094B\u094C]/.test(token);
      var closed=/[\u0902\u0903]/.test(token);
      var value=dead?0:(long||closed)?2:1;
      var reason=dead?'Final virama: 0 as a separate nucleus; review closure on the preceding unit':long?'Long vowel: provisional guru':closed?'Anusvara/visarga: provisional guru; review pronunciation':'Short/inherent vowel: provisional laghu';
      if(/\u094D/.test(token)&&!dead){reason+='; conjunct: review preceding closure and oral syllabification';}
      if(/\u0901/.test(token)){reason+='; chandrabindu does not add a matra automatically';}
      units.push({text:token,suggested:value,value:value,reason:reason,yati:false,reviewed:false,note:''});
      token='';
    }
    for(var i=0;i<chars.length;i++){
      var c=chars[i],prev=token.replace(/[\u200C\u200D]/g,'').slice(-1);
      if(isIndep(c)||isCons(c)){if(token&&prev!=='\u094D'){push();}token+=c;}
      else if(isSign(c)){token+=c;}
      else{push();}
    }
    push();
  });
  return units;
}
function scanText(text){
  return String(text).split(/\r?\n/).filter(function(s){return s.trim();}).map(function(o){
    return {original:o,reading:o,units:tokenize(o),ending:'',note:''};
  });
}
function totalOf(u){return u.reduce(function(s,x){return s+x.value;},0);}
function segmentsOf(u){var r=[],n=0;u.forEach(function(x,i){n+=x.value;if(x.yati||i===u.length-1){r.push(n);n=0;}});return r;}
function endingOf(l,suffix){
  if(l.ending&&l.ending.trim()){return l.ending.trim().normalize('NFC');}
  var words=l.reading.match(/[\u0900-\u0963\u0966-\u097F]+/g)||[];
  return Array.from(words[words.length-1]||'').slice(-suffix).join('');
}

var EXAMPLES=[
 {id:'heer',label:'Heer\u2013Ranjha \u00b7 ragni 23',
  text:'\u0924\u0948 \u0918\u094B\u0921\u093C\u0940 \u091A\u0922\u093C \u0915\u0948, \u0924\u0942\u0901 \u0906 \u091C\u094D\u092F\u093E\u0935\u0948, \u0924\u0947\u0930\u0947 \u0924\u0948 \u092C\u094D\u092F\u093E\u0939 \u0930\u091A\u093E\u090A\u0901\n\u0924\u0947\u0930\u0940 \u0926\u0941\u0932\u094D\u0939\u0928 \u092C\u0923\u0915\u0948, \u0938\u091C \u0938\u0901\u0935\u0930\u0915\u0948, \u0918\u0942\u0901\u0918\u091F \u092E\u0947\u0902 \u0936\u0930\u094D\u092E\u093E\u090A\u0901',
  source:'Anand Kumar Ashodhiya (2026), Heer\u2013Ranjha in the Haryanvi Ragni tradition (Ragnis 23\u201328), RESEARCH REVIEW 11(4), 14\u201320; ragni 23, short quotation (printed p. 18).',
  guide:'Try the opening: \u0924\u0948 = 2 (\u0948), \u0918\u094B = 2 (\u094B), \u0921\u093C\u0940 = 2 (\u0940). These are orthographic starting values, not a verified line scan. Review \u0926\u0941\u0932\u094D\u0939\u0928 and \u091C\u094D\u092F\u093E\u0935\u0948 for oral syllabification. Compare the endings \u0930\u091A\u093E\u090A\u0901 / \u0936\u0930\u094D\u092E\u093E\u090A\u0901; enter a common ending label such as \u0906\u090A\u0901 on both lines if that matches your hearing. This worksheet does not force any metre onto the line.'},
 {id:'adhrajan',label:'Adharajan \u00b7 ragni 24 (short excerpt)',
  text:'\u092E\u0924\u0928\u093E \u092C\u0941\u091D\u0948 \u092C\u093E\u0924 \u0906\u0924\u094D\u092E\u093E \u0930\u094B\u0924\u0940',
  source:'Anand Kumar Ashodhiya (2026), Adharajan ki Haryanvi Saang-Shaili Raginian (Ragnis 24\u201330), SPIJSH 3(5), 129\u2013137; ragni 24, quoted refrain (short excerpt), printed p. 134.',
  guide:'Start with \u092C\u0941 = 1 (\u0941), \u091D\u0948 = 2 (\u0948), \u092C\u093E = 2 (\u093E), \u0930\u094B = 2 (\u094B), \u0924\u0940 = 2 (\u0940). \u092E\u0924\u0928\u093E and \u0906\u0924\u094D\u092E\u093E need review: orthographic units do not resolve consonant closure or schwa loss. Use the reading override or explicit unit boundaries and assign weights by your chosen pronunciation.'}
];
var DEFAULT_SRC='User-supplied text \u2014 add the source here';
var S={lines:[],source:'',guide:'',scannedSource:'',scannedGuide:'',scannedText:'',fromExample:false};
function $(id){return document.getElementById(id);}
function esc(s){return String(s==null?'':s).replace(/[&<>"']/g,function(c){return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];});}
function target(){var v=parseInt($('pw-target').value,10);return isNaN(v)||v<0?0:v;}
function suffix(){var v=parseInt($('pw-suffix').value,10);return isNaN(v)?2:Math.max(1,Math.min(12,v));}
function legend(v){return v===1?'\u0932\u0918\u0941 \u00b7 L':v===2?'\u0917\u0941\u0930\u0941 \u00b7 G':v===0?'elided / non-nuclear':'extended / custom';}
function lg(v){return v===1?'L':v===2?'G':String(v);}
function msg(text,kind){var m=$('pw-msg');m.className='pw-msg '+(kind||'');m.textContent=text||'';m.style.display=text?'block':'none';}
function setGuide(g){var b=$('pw-guide');b.textContent=g||'';b.style.display=g?'block':'none';}
function lineHtml(l,i){
  var rows=l.units.map(function(u,j){
    return '<tr data-l="'+i+'" data-u="'+j+'">'+
    '<td><input class="pw-unit" aria-label="Unit '+(j+1)+' text" data-f="text" value="'+esc(u.text)+'"><div class="pw-small" data-role="lg">'+esc(legend(u.value))+'</div></td>'+
    '<td><input type="number" min="0" max="9" step="1" aria-label="Matras for unit '+(j+1)+'" data-f="value" value="'+u.value+'"><div class="pw-small">Suggested: '+u.suggested+'</div></td>'+
    '<td><label class="pw-chk"><input type="checkbox" data-f="yati"'+(u.yati?' checked':'')+'> Yati after</label><label class="pw-chk"><input type="checkbox" data-f="reviewed"'+(u.reviewed?' checked':'')+'> Reviewed</label></td>'+
    '<td><input aria-label="Annotation for unit '+(j+1)+'" data-f="note" value="'+esc(u.note)+'"><div class="pw-small">'+esc(u.reason)+'</div></td></tr>';
  }).join('');
  return '<section class="pw-card" data-line="'+i+'">'+
  '<h3>Line '+(i+1)+' \u00b7 <span id="pw-total-'+i+'"></span> m\u0101tr\u0101s <span class="pw-pill" id="pw-rev-'+i+'"></span></h3>'+
  '<div class="pw-verse" lang="hi">'+esc(l.original)+'</div>'+
  '<div class="pw-row"><span class="pw-pill pw-acc" id="pw-seg-'+i+'"></span><span class="pw-pill" id="pw-tgt-'+i+'"></span><span class="pw-pill" id="pw-end-'+i+'"></span></div>'+
  '<label class="pw-lab">Alternative oral reading / explicit units<span class="pw-small">Edit pronunciation here. Insert spaces to force a boundary. Applying resets this line\u2019s weights and yati only.</span><input data-l="'+i+'" data-f="reading" value="'+esc(l.reading)+'"></label>'+
  '<p><button type="button" class="pw-btn pw-sm" data-act="apply" data-l="'+i+'">Apply reading to this line</button></p>'+
  '<label class="pw-lab">End-sound label override (optional)<span class="pw-small">Use the same label on lines you judge to rhyme. Blank uses the final written code points.</span><input data-l="'+i+'" data-f="ending" value="'+esc(l.ending)+'"></label>'+
  '<label class="pw-lab">Line / performance notes<input data-l="'+i+'" data-f="note" value="'+esc(l.note)+'"></label>'+
  '<div class="pw-scroll"><table class="pw-table"><thead><tr><th>Unit</th><th>Assigned m\u0101tr\u0101s</th><th>Yati / review</th><th>Evidence &amp; correction</th></tr></thead><tbody>'+rows+'</tbody></table></div>'+
  '<p class="pw-small" id="pw-pat-'+i+'"></p></section>';
}
function refresh(){
  var tg=target(),sf=suffix(),ends=S.lines.map(function(l){return endingOf(l,sf);}),n=0,rv=0;
  S.lines.forEach(function(l,i){
    var t=totalOf(l.units),all=l.units.every(function(u){return u.reviewed;}),e=ends[i],dup=!!e&&ends.filter(function(x){return x===e;}).length>1;
    $('pw-total-'+i).textContent=t;
    var r=$('pw-rev-'+i);r.textContent=all?'Reviewed by user':'Provisional / needs review';r.className='pw-pill '+(all?'pw-ok':'pw-warn');
    $('pw-seg-'+i).textContent='Segments: '+(segmentsOf(l.units).join(' + ')||'\u2014');
    var tp=$('pw-tgt-'+i);if(tg>0){tp.textContent='Target '+tg+'; \u0394 '+(t-tg);tp.className='pw-pill '+(t===tg?'pw-ok':'pw-warn');}else{tp.textContent='No target set';tp.className='pw-pill';}
    var ep=$('pw-end-'+i);ep.textContent='End spelling: '+(e||'\u2014')+(dup?' \u00b7 repeated':'');ep.className='pw-pill'+(dup?' pw-acc':'');
    $('pw-pat-'+i).textContent='Assigned pattern: '+l.units.map(function(u){return u.text+'['+lg(u.value)+']'+(u.yati?' |':'');}).join(' ');
    n+=l.units.length;rv+=l.units.filter(function(u){return u.reviewed;}).length;
  });
  $('pw-stats').innerHTML='<div><b>'+S.lines.length+'</b><span>Verse lines</span></div><div><b>'+n+'</b><span>Editable units</span></div><div><b>'+rv+' / '+n+'</b><span>Manually reviewed</span></div>';
  $('pw-stats').style.display=S.lines.length?'grid':'none';
  $('pw-empty').style.display=S.lines.length?'none':'block';
  $('pw-csv').disabled=$('pw-html').disabled=!S.lines.length;
}
function doScan(){
  var text=$('pw-text').value;
  if(!/[\u0905-\u0939\u0958-\u095F]/.test(text)){msg('No Devanagari verse found. Paste or upload Unicode Devanagari text, not a PDF or image.','err');return;}
  if(text.length>30000){msg('Please scan at most 30,000 characters at a time.','err');return;}
  var lines=scanText(text);
  if(!lines.some(function(l){return l.units.length;})){msg('No scannable units found.','err');return;}
  if(S.lines.length&&!window.confirm('Scanning replaces all current annotations. Export them first if you want to keep them. Continue?')){return;}
  S.lines=lines;S.scannedText=text;S.scannedSource=$('pw-source').value;S.scannedGuide=S.fromExample?$('pw-guide').textContent:'';
  $('pw-lines').innerHTML=lines.map(lineHtml).join('');
  $('pw-stale').style.display='none';msg('Worksheet created. Every unit and weight is editable.','ok');refresh();
}
function markStale(){if(S.lines.length){$('pw-stale').style.display='block';}}
function loadExample(){
  var ex=EXAMPLES.filter(function(x){return x.id===$('pw-example').value;})[0];
  $('pw-text').value=ex.text;$('pw-source').value=ex.source;setGuide(ex.guide);S.fromExample=true;
  markStale();msg('Example loaded in the editor. Choose Scan verse to build the worksheet.','ok');
}
function csvCell(s){return '"'+String(s==null?'':s).replace(/"/g,'""')+'"';}
var RULES='Provisional orthographic scansion; no automatic schwa deletion or consonant-closure redistribution. Long vowels 2; short/inherent 1; anusvara/visarga 2 provisionally; chandrabindu no automatic addition; final virama 0. All assignments editable. Comma, semicolon, danda and | initialize editable yati. Endings are spelling-based, not phonetic rhyme detection.';
function download(name,mime,content){var b=new Blob([content],{type:mime}),a=document.createElement('a');a.href=URL.createObjectURL(b);a.download=name;document.body.appendChild(a);a.click();setTimeout(function(){URL.revokeObjectURL(a.href);a.remove();},800);}
function exportCsv(){
  var tg=target(),sf=suffix();
  var rows=[['source',S.scannedSource],['method',RULES],['comparison_target',tg||'none'],['ending_suffix_codepoints',sf],['worked_example_note',S.scannedGuide],['line','original','reading','line_note','ending_label','segment','unit','akshara','suggested','assigned','weight','yati_after','reviewed','unit_note','rule','line_total','segment_totals']];
  S.lines.forEach(function(l,i){var seg=1;l.units.forEach(function(u,j){rows.push([i+1,l.original,l.reading,l.note,endingOf(l,sf),seg,j+1,u.text,u.suggested,u.value,lg(u.value),u.yati,u.reviewed,u.note,u.reason,totalOf(l.units),segmentsOf(l.units).join('+')]);if(u.yati){seg++;}});});
  download('pingal-worksheet.csv','text/csv;charset=utf-8','\ufeff'+rows.map(function(r){return r.map(csvCell).join(',');}).join('\r\n'));
  msg('Annotated CSV downloaded.','ok');
}
function exportHtml(){
  var tg=target(),sf=suffix();
  var h='<!doctype html><html lang="en"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>Annotated Pingal worksheet</title><style>body{font:16px/1.65 system-ui,sans-serif;max-width:700px;margin:auto;padding:20px;color:#222}h1{font-size:24px}table{border-collapse:collapse;width:100%;font-size:13px}td,th{border:1px solid #bbb;padding:6px;text-align:left}.scroll{overflow-x:auto}section{margin-top:24px}p{overflow-wrap:anywhere}@media print{body{max-width:none;padding:0}tr{break-inside:avoid}}</style><h1>Annotated Pingal worksheet</h1><p>'+esc(S.scannedSource)+'</p><p>'+esc(RULES)+'</p><p>Comparison target: '+(tg||'none')+' m\u0101tr\u0101s per line; ending suffix: '+sf+' Unicode code points. Exported '+new Date().toISOString()+'.</p><p>'+esc(S.scannedGuide)+'</p>';
  h+=S.lines.map(function(l,i){return '<section><h2>Line '+(i+1)+'</h2><p>'+esc(l.original)+'</p><p>Reading: '+esc(l.reading)+'</p><p>Assigned total: '+totalOf(l.units)+'; segments: '+segmentsOf(l.units).join(' + ')+'; ending label: '+esc(endingOf(l,sf))+'</p><p>'+esc(l.note)+'</p><div class="scroll"><table><thead><tr><th>Unit</th><th>Suggested</th><th>Assigned</th><th>Yati after</th><th>Reviewed</th><th>Notes / rule</th></tr></thead><tbody>'+l.units.map(function(u){return '<tr><td>'+esc(u.text)+'</td><td>'+u.suggested+'</td><td>'+u.value+'</td><td>'+(u.yati?'yes':'')+'</td><td>'+(u.reviewed?'yes':'no')+'</td><td>'+esc(u.note)+'<br>'+esc(u.reason)+'</td></tr>';}).join('')+'</tbody></table></div></section>';}).join('');
  download('pingal-worksheet.html','text/html;charset=utf-8',h+'</html>');
  msg('Printable HTML downloaded. Open it in your browser, then use Print / Save as PDF.','ok');
}
document.addEventListener('DOMContentLoaded',function(){
  var ex=$('pw-example');EXAMPLES.forEach(function(x){var o=document.createElement('option');o.value=x.id;o.textContent=x.label;ex.appendChild(o);});
  $('pw-source').value=DEFAULT_SRC;
  $('pw-load').addEventListener('click',loadExample);
  $('pw-scan').addEventListener('click',doScan);
  $('pw-csv').addEventListener('click',exportCsv);
  $('pw-html').addEventListener('click',exportHtml);
  $('pw-target').addEventListener('input',refresh);$('pw-suffix').addEventListener('input',refresh);
  $('pw-source').addEventListener('input',markStale);
  $('pw-text').addEventListener('input',function(){if(S.fromExample){S.fromExample=false;setGuide('');$('pw-source').value=DEFAULT_SRC;}markStale();});
  $('pw-file').addEventListener('change',function(ev){
    var f=ev.target.files[0];if(!f){return;}
    var r=new FileReader();r.onload=function(){$('pw-text').value=String(r.result);S.fromExample=false;setGuide('');$('pw-source').value='User-supplied file: '+f.name+' \u2014 add the source here';markStale();msg('File loaded into the editor. Choose Scan verse to build the worksheet.','ok');};
    r.onerror=function(){msg('The file could not be read.','err');};r.readAsText(f,'utf-8');
  });
  var L=$('pw-lines');
  L.addEventListener('click',function(ev){
    var b=ev.target.closest('[data-act="apply"]');if(!b){return;}
    var i=+b.getAttribute('data-l'),l=S.lines[i],units=tokenize(l.reading);
    if(!units.length){msg('This reading has no scannable Devanagari units.','err');return;}
    l.units=units;var sec=b.closest('section');var tmp=document.createElement('div');tmp.innerHTML=lineHtml(l,i);sec.parentNode.replaceChild(tmp.firstChild,sec);msg('','');refresh();
  });
  function onEdit(ev){
    var el=ev.target,f=el.getAttribute('data-f');if(!f){return;}
    var tr=el.closest('tr[data-u]'),i,l,u;
    if(tr){i=+tr.getAttribute('data-l');l=S.lines[i];u=l.units[+tr.getAttribute('data-u')];}
    else{i=+el.getAttribute('data-l');l=S.lines[i];}
    if(u){
      if(f==='text'){u.text=el.value;u.reviewed=false;tr.querySelector('[data-f="reviewed"]').checked=false;if(!u.note){u.note='Unit text changed manually; weight retained \u2014 review.';tr.querySelector('[data-f="note"]').value=u.note;}}
      else if(f==='value'){var v=parseInt(el.value,10);if(isNaN(v)){return;}v=Math.max(0,Math.min(9,v));u.value=v;u.reviewed=true;tr.querySelector('[data-f="reviewed"]').checked=true;tr.querySelector('[data-role="lg"]').textContent=legend(v);}
      else if(f==='yati'){u.yati=el.checked;}
      else if(f==='reviewed'){u.reviewed=el.checked;}
      else if(f==='note'){u.note=el.value;}
    }else{
      if(f==='reading'){l.reading=el.value;}else if(f==='ending'){l.ending=el.value;}else if(f==='note'){l.note=el.value;}
    }
    msg('','');refresh();
  }
  L.addEventListener('input',onEdit);L.addEventListener('change',function(ev){if(ev.target.type==='checkbox'){onEdit(ev);}});
  refresh();
});

})();
</script>
{:/nomarkdown}

[← Research portal]({{ '/research/' | relative_url }})

{% include footer.html %}
