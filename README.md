[index.html](https://github.com/user-attachments/files/36362908/index.html)
<!DOCTYPE html>
<html lang="en" class="dark"><head><script data-bard-client-injected="true">
  document.addEventListener('input', (event) => {
    if (event.target && (event.target.isContentEditable || event.target.hasAttribute('contenteditable'))) {
      const clonedDoc = document.cloneNode(true);
      const injectedScripts = clonedDoc.querySelectorAll('[data-bard-client-injected="true"]');
      injectedScripts.forEach(el => el.remove());
      window.parent.postMessage({
        type: 'inlineEdit',
        html: '<!DOCTYPE html>\n' + clonedDoc.documentElement.outerHTML
      }, '*');
    }
  });
</script><script data-bard-client-injected="true">(function(){'use strict';window.addEventListener("message",a=>{a.data&&a.data.type==="SUPPLEMENTAL_DATA_UPDATE"&&window.dispatchEvent(new CustomEvent("supplementaldataupdate",{detail:a.data.data}))});}).call(this);
</script><script data-bard-client-injected="true">(function() {
  const SCROLL_KEYS = new Set([
    'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight',
    ' ', 'Spacebar', 'PageUp', 'PageDown', 'Home', 'End',
  ]);
  const HORIZONTAL_KEYS = new Set(['ArrowLeft', 'ArrowRight']);

  function isTextEntryTarget(target) {
    if (!target) return false;
    const tagName = target.tagName;
    return tagName === 'INPUT' || tagName === 'TEXTAREA' ||
        tagName === 'SELECT' || target.isContentEditable === true;
  }

  // An element absorbs the key only if it both overflows on the axis being
  // scrolled and is configured to scroll on that axis. The cheap dimension
  // test runs first because getComputedStyle forces a style recalc, and this
  // runs on every keypress. Each axis is read from its own longhand: the
  // 'overflow' shorthand serializes as two values when the axes differ, which
  // is the common 'overflow-x: hidden; overflow-y: auto' pane.
  function canScroll(node, horizontal) {
    const overflows = horizontal ? node.scrollWidth > node.clientWidth
                                 : node.scrollHeight > node.clientHeight;
    if (!overflows) return false;
    const style = window.getComputedStyle(node);
    const overflow = horizontal ? style.overflowX : style.overflowY;
    return overflow === 'auto' || overflow === 'scroll';
  }

  // Walks up from the event target so nested scrollers keep their behavior.
  // <body> is included because pages that pin the root height make it the
  // scroll container.
  function hasScrollableAncestor(target, horizontal) {
    let node = target;
    while (node && node !== document.documentElement) {
      if (canScroll(node, horizontal)) return true;
      node = node.parentElement;
    }
    return false;
  }

  function rootCanScroll(horizontal) {
    const scroller = document.scrollingElement || document.documentElement;
    if (!scroller) return false;
    // Tolerate a pixel of rounding so subpixel layouts do not look scrollable.
    return horizontal ? scroller.scrollWidth > window.innerWidth + 1
                      : scroller.scrollHeight > window.innerHeight + 1;
  }

  window.addEventListener('keydown', function(event) {
    if (!SCROLL_KEYS.has(event.key)) return;
    if (event.defaultPrevented) return;
    // Alt and Meta turn arrows into browser history navigation, and Ctrl is
    // reserved for shortcuts, so none of them are scroll intent.
    if (event.altKey || event.metaKey || event.ctrlKey) return;

    const target = event.target;
    if (isTextEntryTarget(target)) return;

    // Anything that can still absorb the scroll gets to keep it.
    const horizontal = HORIZONTAL_KEYS.has(event.key);
    if (rootCanScroll(horizontal)) return;
    if (hasScrollableAncestor(target, horizontal)) return;

    event.preventDefault();
  }, {capture: true, passive: false});
})();</script><script data-bard-client-injected="true">
let realOriginalGetUserMedia = null;
if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
  realOriginalGetUserMedia = navigator.mediaDevices.getUserMedia.bind(navigator.mediaDevices);
}

(function() {
  if (navigator.mediaDevices && navigator.mediaDevices.__proto__) {
    try {
      Object.defineProperty(navigator.mediaDevices.__proto__, 'getUserMedia', {
        get: function() {
          return undefined; // Or throw an error
        },
        configurable: false
      });
    } catch (error) {
      console.error("Error defining prototype getter:", error);
    }
  }
})();

(function() {
  const pendingMediaResolvers = {};
  let nextMediaPromiseId = 0;

  function requestMediaPermissions(constraints) {
    const mediaPromiseId = nextMediaPromiseId++;
    const promise = new Promise((resolve, reject) => {
      pendingMediaResolvers[mediaPromiseId] = (granted) => {
        delete pendingMediaResolvers[mediaPromiseId];
        resolve(granted);
      };
    });

    window.parent.postMessage({
      type: 'requestMediaPermission',
      constraints: constraints,
      promiseId: mediaPromiseId,
    }, '*');

    return promise;
  }

  let originalGetUserMedia = realOriginalGetUserMedia;

  function interceptGetUserMedia() {
    if (navigator.mediaDevices) {
      Object.defineProperty(navigator.mediaDevices, 'getUserMedia', {
        value: function(constraints) {
          return requestMediaPermissions(constraints).then((granted) => {
            if (granted) {
              if (originalGetUserMedia) {
                return originalGetUserMedia(constraints);
              } else {
                throw new Error("Original getUserMedia not available.");
              }
            } else {
              throw new DOMException('Permission denied', 'NotAllowedError');
            }
          });
        },
        writable: false,
        configurable: false
      });
    }
  }

  interceptGetUserMedia();

  const observer = new MutationObserver(function(mutationsList, observer) {
    for (const mutation of mutationsList) {
      if (mutation.type === 'reconfigured' && mutation.name === 'getUserMedia' && mutation.object === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'attributes' && mutation.attributeName === 'getUserMedia' && mutation.target === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'childList' && mutation.addedNodes) {
        mutation.addedNodes.forEach(node => {
          if (node === navigator.mediaDevices) {
            interceptGetUserMedia();
          }
        });
      }
    }
  });

  function interceptSpeechRecognition() {
    if (!window.SpeechRecognition && !window.webkitSpeechRecognition) {
      return;
    }

    const OriginalSpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;

    const SpeechRecognitionWrapper = function(...args) {
      const recognizer = new OriginalSpeechRecognition(...args);
      const originalStart = recognizer.start.bind(recognizer);

      recognizer.start = function() {
        requestMediaPermissions({ audio: true }).then(granted => {
          if (granted) {
            originalStart();
          } else {
            const errorEvent = new SpeechRecognitionErrorEvent('error');
            errorEvent.error = 'not-allowed'; // This is the standard error for permission denial.
            recognizer.dispatchEvent(errorEvent);
          }
        });
      };

      return recognizer;
    };

    SpeechRecognitionWrapper.prototype = OriginalSpeechRecognition.prototype;
    SpeechRecognitionWrapper.prototype.constructor = SpeechRecognitionWrapper;

    if (window.SpeechRecognition) {
      window.SpeechRecognition = SpeechRecognitionWrapper;
    }
    if (window.webkitSpeechRecognition) {
      window.webkitSpeechRecognition = SpeechRecognitionWrapper;
    }
  }

  interceptSpeechRecognition();

  window.addEventListener('message', function(event) {
    if (event.data) {
      if (event.data.type === 'resolveMediaPermission') {
        const { promiseId, granted } = event.data;
        if (pendingMediaResolvers[promiseId]) {
          pendingMediaResolvers[promiseId](granted);
        }
      }
    }
  });

})();</script><script ws-interception-config="{&quot;parentOrigin&quot;:&quot;https://gemini.google.com&quot;,&quot;proxiedDomains&quot;:[]}" data-bard-client-injected="true">(function(){'use strict';var u=typeof Object.defineProperties=="function"?Object.defineProperty:function(b,d,e){if(b==Array.prototype||b==Object.prototype)return b;b[d]=e.value;return b};function v(b){b=["object"==typeof globalThis&&globalThis,b,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var d=0;d<b.length;++d){var e=b[d];if(e&&e.Math==Math)return e}throw Error("Cannot find global object");}var w=v(this);
function y(b,d){if(d)a:{var e=w;b=b.split(".");for(var h=0;h<b.length-1;h++){var k=b[h];if(!(k in e))break a;e=e[k]}b=b[b.length-1];h=e[b];d=d(h);d!=h&&d!=null&&u(e,b,{configurable:!0,writable:!0,value:d})}}function z(b){function d(h){return b.next(h)}function e(h){return b.throw(h)}return new Promise(function(h,k){function m(n){n.done?h(n.value):Promise.resolve(n.value).then(d,e).then(m,k)}m(b.next())})}y("globalThis",function(b){return b||w});/*

 Copyright The Closure Library Authors.
 SPDX-License-Identifier: Apache-2.0
*/
function A(b,d){function e(){}e.prototype=d.prototype;b.i=d.prototype;b.prototype=new e;b.prototype.constructor=b;b.h=function(h,k,m){for(var n=Array(arguments.length-2),p=2;p<arguments.length;p++)n[p-2]=arguments[p];return d.prototype[k].apply(h,n)}};function B(b,d,e="*"){function h(a){if(typeof a==="string")return F.encode(a).buffer;if(a instanceof ArrayBuffer)return a.slice(0);if(ArrayBuffer.isView(a))return a.buffer.slice(a.byteOffset,a.byteOffset+a.byteLength);throw Error("Invalid data type");}function k(a){a=h(a);var f={type:"send",data:new Uint8Array(a)},g;(g=r)==null||g.postMessage(f,[a])}function m(){if(!r)throw Error("Data port not captured yet.");r.onmessage=a=>{if(a.data.type==="message"){a=new MessageEvent("message",{data:G.decode(a.data.data)});
let f;(f=c.onmessage)==null||f.call(c,a);c.dispatchEvent(a)}}}function n(){if(!t)throw Error("Control port not captured yet.");t.onmessage=a=>{switch(a.data.type){case "open":l=1;var f=new Event("open"),g;(g=c.onopen)==null||g.call(c,f);c.dispatchEvent(f);q.forEach(H=>{k(H)});q=[];break;case "close":g=a.data;l=3;g=new CloseEvent("close",{code:g.code,reason:g.reason,wasClean:g.wasClean});(f=c.onclose)==null||f.call(c,g);c.dispatchEvent(g);break;case "error":l=3;f=new Event("error");let x;(x=c.onerror)==
null||x.call(c,f);c.dispatchEvent(f)}}}function p(a){return z(function*(){var f=new MessageChannel;t=f.port1;var g=new MessageChannel;r=g.port1;n();m();window.parent.postMessage({type:"websocket_open",portOrdering:["control","data"],url:b,protocols:a||[],connectionId:I},e,[f.port2,g.port2])}())}var c=Reflect.construct(EventTarget,[],new.target);c.CONNECTING=0;c.OPEN=1;c.CLOSING=2;c.CLOSED=3;c.url=b;c.binaryType="arraybuffer";c.protocol="";c.extensions="";var l=0,t=null,r=null,q=[],F=new TextEncoder,
G=new TextDecoder;c.onopen=null;c.onmessage=null;c.onclose=null;c.onerror=null;Object.defineProperty(c,"readyState",{get:()=>l,enumerable:!0,configurable:!0});Object.defineProperty(c,"bufferedAmount",{get:()=>{var a=0;q.forEach(f=>{a+=typeof f==="string"?f.length:f.byteLength});return a},enumerable:!0,configurable:!0});var I=function(){var a;return((a=globalThis.crypto)==null?0:a.randomUUID)?globalThis.crypto.randomUUID():"xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx".replace(/[xy]/g,f=>{var g=Math.random()*
16|0;return(f==="x"?g:g&3|8).toString(16)})}();c.send=a=>{if(l===1)a instanceof Blob?a.arrayBuffer().then(f=>{k(f)}):k(a);else if(l===0)if(typeof a==="string")q.push(a);else if(a instanceof ArrayBuffer||ArrayBuffer.isView(a))q.push(h(a));else throw Error("Sending Blob is not supported before the connection is open.");else console.debug("WebSocket send called in CLOSING or CLOSED state; ignored.")};c.close=(a=1E3,f="")=>{if(l!==2&&l!==3){l=2;a={type:"close",code:a,reason:f,wasClean:a===1E3};var g;
(g=t)==null||g.postMessage(a)}};Promise.resolve().then(()=>p(d));return c}A(B,EventTarget);var C=document.currentScript,D=C==null?void 0:C.getAttribute("ws-interception-config");if(!D)throw Error("WebSocket Interceptor: Missing ws-interception-config attribute in the script tag.");var E=JSON.parse(D);if(!E.parentOrigin||typeof E.parentOrigin!=="string")throw Error("WebSocket Interceptor: Invalid parentOrigin in ws-interception-config");
(function(b){var d=Object.getOwnPropertyDescriptor(window,"WebSocket");if(!d||d.writable||d.configurable)d=Object.assign(function(e,h){try{let k=(new URL(e)).hostname;if(b.proxiedDomains.some(m=>k===m||k.endsWith(`.${m}`)))return new B(e,h,b.parentOrigin)}catch(k){throw window.parent.postMessage({type:"websocket_blocked",url:e,reason:"blocked_invalid_url"},b.parentOrigin),new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");}window.parent.postMessage({type:"websocket_blocked",
url:e,reason:"blocked_domain_not_allowlisted"},b.parentOrigin);throw new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");},{CONNECTING:0,OPEN:1,CLOSING:2,CLOSED:3}),Object.defineProperty(window,"WebSocket",{value:d,writable:!1,configurable:!1})})({proxiedDomains:E.proxiedDomains||[],parentOrigin:E.parentOrigin});}).call(this);
</script><script data-bard-client-injected="true">((function(modelInformation) {
  const originalFetch = window.fetch;
  // TODO: b/421908508 - Move these out of the script and match all generative AI model calls.
  let googleLlmBaseApiUrls = [
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':streamGenerateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageEditModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageTransformModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.ttsModelName + ':generateContent',
  ];
  modelInformation.deprecatedTextModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
    );
  });
  modelInformation.deprecatedImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predict',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predictLongRunning',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedGenerateImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedImageTransformModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });

  const pendingFetchResolvers = {};
  let nextPromiseId = 0;

  function handleStringInput(input, optionsArgument) {
    const actualUrl = input;
    const fetchCallArgs = [actualUrl, optionsArgument];
    const effectiveOptions = optionsArgument || {};
    const bodyForApiKeyCheck = effectiveOptions.body;
    const bodyForPostMessage = effectiveOptions.body;
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  function handleRequestInput(input, optionsArgument) {
    const actualUrl = input.url;
    const fetchCallArgs = [input, optionsArgument];
    const effectiveOptions = { method: input.method, headers: new Headers(input.headers) };
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (optionsArgument) {
      if (optionsArgument.method) effectiveOptions.method = optionsArgument.method;
      if (optionsArgument.headers) effectiveOptions.headers = new Headers(optionsArgument.headers);
      if ('body' in optionsArgument) {
        bodyForApiKeyCheck = optionsArgument.body;
        bodyForPostMessage = optionsArgument.body;
      } else {
        bodyForApiKeyCheck = undefined;
        bodyForPostMessage = input.body;
      }
    } else {
      bodyForApiKeyCheck = undefined;
      bodyForPostMessage = input.body;
    }
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  window.fetch = function(input, optionsArgument) {
    let actualUrl;
    let fetchCallArgs;
    let effectiveOptions = {};
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (typeof input === 'string') {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleStringInput(input, optionsArgument));
    } else if (input instanceof Request) {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleRequestInput(input, optionsArgument));
    } else {
      return originalFetch.apply(window, [input, optionsArgument]);
    }

    effectiveOptions.method = effectiveOptions.method || 'GET';
    if (!effectiveOptions.headers) {
      effectiveOptions.headers = new Headers();
    }


    if (typeof actualUrl === 'string' && googleLlmBaseApiUrls.some((url) => actualUrl.startsWith(url))) {
      let apiKeyIsNull = true;

      const regex = new RegExp("models/([^:]+)");
      const modelNameMatch = actualUrl.match(regex);
      const modelName = modelNameMatch ? modelNameMatch[1] : 'unspecified';


      try {
        const urlObject = new URL(actualUrl);  // Use URL object for robust parsing
        const apiKeyParam = urlObject.searchParams.get('key');
        if (apiKeyParam) {
          apiKeyIsNull = false;
        }
      } catch (e) {
        // Continue checks even if URL parsing fails
      }

      if (apiKeyIsNull && effectiveOptions.headers) {
        const h = new Headers(effectiveOptions.headers);
        const apiKeyHeaderValue = h.get('X-API-Key') || h.get('x-api-key');
        if (apiKeyHeaderValue) {
          apiKeyIsNull = false;
          return originalFetch.apply(window, fetchCallArgs);
        }
      }

      if (apiKeyIsNull && effectiveOptions.method && ['POST', 'PUT', 'PATCH'].includes(effectiveOptions.method.toUpperCase()) && typeof bodyForApiKeyCheck === 'string') {
        try {
          const bodyData = JSON.parse(bodyForApiKeyCheck);
          if (bodyData && bodyData.apiKey) {
            apiKeyIsNull = false;
            return originalFetch.apply(window, fetchCallArgs);
          }
        } catch (e) {
          // Ignore JSON parsing errors
        }
      }

      if(apiKeyIsNull) {
        const promiseId = nextPromiseId++;
        const promise = new Promise((resolve) => {
          pendingFetchResolvers[promiseId] = (resolvedResponse) => {
            delete pendingFetchResolvers[promiseId];
            resolve(resolvedResponse);
          };
        });

        let serializedBodyForPostMessage;
        if (typeof bodyForPostMessage === 'string' || bodyForPostMessage == null) {
            serializedBodyForPostMessage = bodyForPostMessage;
        } else if (bodyForPostMessage instanceof ReadableStream) {
            serializedBodyForPostMessage = null;
        } else {
            try {
                serializedBodyForPostMessage = JSON.stringify(bodyForPostMessage);
            } catch (e) {
                serializedBodyForPostMessage = null;
            }
        }

        const messageOptions = {
            method: effectiveOptions.method,
            headers: Object.fromEntries(new Headers(effectiveOptions.headers).entries()),
            body: serializedBodyForPostMessage
        };

        window.parent.postMessage({
          type: 'requestFetch',
          url: actualUrl,
          modelName: modelName,
          options: messageOptions,
          promiseId: promiseId,
        }, '*');

        return promise;
      }
      return originalFetch.apply(window, fetchCallArgs);
    }
    return originalFetch.apply(window, fetchCallArgs);
  };

  window.addEventListener('message', function(event) {
    if (event.data && event.data.type === 'resolveFetch') {
      const { promiseId, response } = event.data;
      if (pendingFetchResolvers[promiseId]) {
        try {
          const reconstructedResponse = new Response(response.body, {
            status: response.status,
            statusText: response.statusText,
            headers: new Headers(response.headers),
          });
          pendingFetchResolvers[promiseId](reconstructedResponse);
        } catch (error) {
          pendingFetchResolvers[promiseId](new Response(null, { status: 500, statusText: "Interceptor Response Reconstruction Error" }));
        }
      }
    }
  });

}))({"textModelName":"gemini-3.5-flash-lite","imageModelName":"imagen-4.0-generate-001","imageEditModelName":"gemini-3.1-flash-image","imageTransformModelName":"gemini-3-pro-image","videoModelName":"veo-2.0-generate-001","ttsModelName":"gemini-2.5-flash-preview-tts","deprecatedTextModelNames":["gemini-2.0-flash","gemini-2.5-flash","gemini-2.5-flash-preview-04-17","gemini-2.5-flash-preview-05-20","gemini-2.5-flash-preview-09-2025","gemini-3-flash-preview","gemini-3.8-flash"],"deprecatedImageModelNames":["imagen-3.0-generate-001","imagen-3.0-generate-002"],"deprecatedGenerateImageModelNames":["gemini-2.5-flash-image-preview","gemini-2.5-flash-image","gemini-3.1-flash-image-preview"],"deprecatedImageTransformModelNames":["gemini-3-pro-image-preview-11-2025"]})</script><script data-bard-client-injected="true">(function() {
  const OVERLAY_SELECTOR =
    'dialog[open], [role="dialog"], [role="alertdialog"], [role="menu"], [role="listbox"], [role="combobox"]';

  function isVisibleOverlay(element) {
    if (element.closest('[hidden], [aria-hidden="true"], [inert]')) {
      return false;
    }
    if (window.getComputedStyle(element).visibility === 'hidden') {
      return false;
    }
    for (let cur = element; cur; cur = cur.parentElement) {
      if (window.getComputedStyle(cur).display === 'none') {
        return false;
      }
    }
    return true;
  }

  function hasOpenOverlay() {
    const candidates = document.querySelectorAll(OVERLAY_SELECTOR);
    for (let i = 0; i < candidates.length; i++) {
      if (isVisibleOverlay(candidates[i])) {
        return true;
      }
    }
    try {
      if (document.querySelector('[popover]:popover-open')) {
        return true;
      }
    } catch (e) {
      // Ignore engines that do not support :popover-open.
    }
    return false;
  }

  function isNonEmptySearchInput(target) {
    return (
      Boolean(target) &&
      target.tagName === 'INPUT' &&
      typeof target.type === 'string' &&
      target.type.toLowerCase() === 'search' &&
      typeof target.value === 'string' &&
      target.value.length > 0
    );
  }

  function shouldIgnoreEscape(event) {
    return (
      event.key !== 'Escape' ||
      event.altKey ||
      event.ctrlKey ||
      event.metaKey ||
      event.shiftKey ||
      event.isComposing ||
      event.repeat ||
      event.keyCode === 229 ||
      isNonEmptySearchInput(event.target)
    );
  }

  let shouldIgnoreCaptureState = false;

  window.addEventListener(
    'keydown',
    function(event) {
      if (event.key === 'Escape') {
        shouldIgnoreCaptureState =
          hasOpenOverlay() || isNonEmptySearchInput(event.target);
      }
    },
    {capture: true},
  );

  window.addEventListener('keydown', function(event) {
    if (
      shouldIgnoreEscape(event) ||
      event.defaultPrevented ||
      shouldIgnoreCaptureState
    ) {
      return;
    }
    const wasBlockedOnCapture = shouldIgnoreCaptureState;
    queueMicrotask(function() {
      if (event.defaultPrevented || wasBlockedOnCapture) {
        return;
      }
      if (window.parent && window.parent !== window) {
        window.parent.postMessage({'type': 'escapeKey'}, '*');
      }
    });
  });
})();</script><script data-bard-client-injected="true">(function() {
  function normalizeSlug(str) {
    try {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^p{L}p{N}s_-]/gu, '')
        .replace(/s+/g, '-');
    } catch (e) {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^a-z0-9s_-]/g, '')
        .replace(/s+/g, '-');
    }
  }

  function findTargetElement(hash) {
    if (!hash || hash === '#') {
      return null;
    }
    const rawId = hash.startsWith('#') ? hash.slice(1) : hash;
    let decodedId = rawId;
    try {
      decodedId = decodeURIComponent(rawId);
    } catch (e) {
      // Ignore URI malformed errors.
    }

    // 1. Direct ID match (raw and decoded).
    let target = document.getElementById(rawId) || document.getElementById(decodedId);
    if (target) {
      return target;
    }

    // 2. Name attribute match (<a name="...">).
    try {
      if (typeof CSS !== 'undefined' && CSS.escape) {
        target =
          document.querySelector('[name="' + CSS.escape(rawId) + '"]') ||
          document.querySelector('[name="' + CSS.escape(decodedId) + '"]');
      } else {
        const namedElements = document.getElementsByName(rawId);
        if (namedElements && namedElements.length > 0) {
          return namedElements[0];
        }
      }
    } catch (e) {
      // Ignore querySelector syntax errors.
    }
    if (target) {
      return target;
    }

    // 3. Match heading text by slug (for Markdown TOCs where headings lack explicit IDs).
    const targetSlug = normalizeSlug(decodedId);
    if (targetSlug) {
      for (const heading of document.querySelectorAll('h1, h2, h3, h4, h5, h6')) {
        if (normalizeSlug(heading.textContent || '') === targetSlug) {
          return heading;
        }
      }
    }

    return null;
  }

  document.addEventListener('click', function(event) {
    const target = event.target;
    const anchor = target && typeof target.closest === 'function' ? target.closest('a') : null;
    if (!anchor) {
      return;
    }

    const href = anchor.getAttribute('href');
    if (
      !href ||
      href.trim().toLowerCase().startsWith('javascript:') ||
      anchor.hasAttribute('download')
    ) {
      return;
    }

    // Check if the link is an in-page hash / anchor link.
    if (href.startsWith('#')) {
      event.preventDefault();
      const targetElement = findTargetElement(href);
      if (targetElement) {
        targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
      }
      return;
    }

    // Check if the URL has the same origin/pathname but with a hash.
    try {
      const url = new URL(anchor.href, window.location.href);
      if (
        url.hash &&
        url.origin === window.location.origin &&
        url.pathname === window.location.pathname
      ) {
        event.preventDefault();
        const targetElement = findTargetElement(url.hash);
        if (targetElement) {
          targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
        }
        return;
      }
    } catch (e) {
      // Fall through if URL parsing fails.
    }

    // For all external or full navigation links, prevent iframe-level navigation
    // (which breaks in AGSA WebView or sandboxed iframes) and ensure they open
    // safely in a new tab/window.
    if (anchor.target !== '_blank') {
      event.preventDefault();
      window.open(anchor.href, '_blank', 'noopener,noreferrer');
    }
  }, {capture: true});
})();</script><script data-bard-client-injected="true">(function(){'use strict';function a(){window.parent.postMessage({type:"interaction"},"*")}window.addEventListener("click",a,{capture:!0,passive:!0});window.addEventListener("touchstart",a,{capture:!0,passive:!0});window.addEventListener("keydown",a,{capture:!0,passive:!0});}).call(this);
</script><script data-bard-client-injected="true">(function() {
  const originalConsoleLog = console.log;
  const originalConsoleError = console.error;

    /**
   * Normalizes an error event or a promise rejection reason into a structured error object.
   * @param {*} errorEventOrReason The error object or reason.
   * @return {object} Structured error data { message, name, stack }.
   */
  function getErrorObject(errorEventOrReason) {
    if (errorEventOrReason instanceof Error) {
      return {
        message: errorEventOrReason.message,
        name: errorEventOrReason.name,
        stack: errorEventOrReason.stack,
      };
    }
    // Fallback for non-Error objects.
    try {
      return {
        message: JSON.stringify(errorEventOrReason),
        name: 'UnknownErrorType',
        stack: null,
      };
    } catch (e) {
      return {
        message: String(errorEventOrReason),
        name: 'UnknownErrorTypeNonStringifiable',
        stack: null,
      };
    }
  }

  /**
   * Converts an array of arguments (from log/error) into a single string.
   * Handles Error objects specially to include their message and stack.
   * @param {Array<*>} args - Arguments passed to console methods.
   * @return {string} A string representation of the arguments.
   */
  function stringifyArgs(args) {
    return args
      .map((arg) => {
        if (arg instanceof Error) {
          const {message, stack} = arg;
          return `Error: ${message}${stack ? ('\nStack: ' + stack) : ''}`;
        }
        if (typeof arg === 'object' && arg !== null) {
          try {
            return JSON.stringify(arg);
          } catch (error) {
            return '[Circular Object]';
          }
        } else {
          return String(arg);
        }
      })
      .join(' ');
  }

  console.log = function(...args) {
    const logString = stringifyArgs(args);
    window.parent.postMessage({ type: 'log', message: logString }, '*');
    originalConsoleLog.apply(console, args);
  };

  console.error = function(...args) {
    let errorData;
    if (args.length > 0 && args[0] instanceof Error) {
      const err = args[0];
      // If the first arg is an Error, capture its details.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        ...getErrorObject(err),
        rawArgsString: stringifyArgs(args.slice(1)),
        timestamp: new Date().toISOString(),
      };
    } else {
      // If not an Error object, treat all args as a general error message.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        message: stringifyArgs(args),
        name: 'ConsoleLoggedError',
        stack: null,
        timestamp: new Date().toISOString(),
      };
    }
    window.parent.postMessage(errorData, '*');
    originalConsoleError.apply(console, args);
  };

  // Listen for global unhandled synchronous errors.
  window.addEventListener('error', function(event) {
    const errorDetails = event.error ? getErrorObject(event.error) : {
      message: event.message,
      name: 'GlobalError',
      stack: null,
      filename: event.filename,
      lineno: event.lineno,
      colno: event.colno,
    };

    window.parent.postMessage({
      type: 'error',
      source: 'global',
      ...errorDetails,
      message: errorDetails.message || event.message,
      timestamp: new Date().toISOString(),
    }, '*');
  });

  // Listen for unhandled promise rejections (asynchronous errors).
  window.addEventListener('unhandledrejection', function(event) {
    const errorDetails = getErrorObject(event.reason);

    window.parent.postMessage({
      type: 'error',
      source: 'unhandledrejection',
      ...errorDetails,
      message: errorDetails.message || 'Unhandled Promise Rejection',
      timestamp: new Date().toISOString(),
    }, '*');
  });

})();</script>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
  <title>Curated Archive — Mixed Portrait &amp; Landscape Gallery</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600&amp;family=Playfair+Display:ital,wght@0,500;0,600;1,400&amp;display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            serif: ['Playfair Display', 'Georgia', 'serif'],
          },
          colors: {
            obsidian: '#0b0c0e',
            charcoal: '#121417',
            slatecard: '#181b20',
            hairline: 'rgba(255, 255, 255, 0.09)',
          }
        }
      }
    };
  </script>
  <style>
    /* Base darkroom styling & custom scrollbars */
    html, body {
      background-color: #0b0c0e;
      color: #f3f4f6;
      -webkit-tap-highlight-color: transparent;
      scroll-behavior: smooth;
    }

    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #0b0c0e;
    }
    ::-webkit-scrollbar-thumb {
      background: #272b33;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #3b414d;
    }

    /* Editorial layout blocks for zero-gap asymmetric sets */
    .set-editorial-flow {
      display: flex;
      flex-direction: column;
      gap: 0.75rem;
      width: 100%;
    }
    @media (min-width: 640px) {
      .set-editorial-flow {
        gap: 1rem;
      }
    }

    .editorial-frame {
      position: relative;
      overflow: hidden;
      border-radius: 1rem;
      background-color: #121417;
      border: 1px solid rgba(255, 255, 255, 0.06);
      box-shadow: 0 12px 36px rgba(0, 0, 0, 0.45);
      transform: translateZ(0);
      transition: border-color 0.3s ease, transform 0.3s ease;
    }
    .editorial-frame:hover {
      border-color: rgba(255, 255, 255, 0.22);
    }
    .editorial-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
      transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .editorial-frame:hover img {
      transform: scale(1.018);
    }

    /* Subtle fade-in animation for sequential frames */
    @keyframes cardReveal {
      from {
        opacity: 0;
        transform: translateY(12px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .card-animate {
      animation: cardReveal 0.35s cubic-bezier(0.22, 1, 0.36, 1) both;
    }

    /* Hide horizontal scrollbar on filter pill strip while keeping swipe scroll */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Lightbox image smooth zoom & drag transitions */
    #lightbox-img {
      transition: transform 0.25s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.2s ease;
      user-select: none;
      -webkit-user-select: none;
      touch-action: none;
    }
    #lightbox-img.is-dragging {
      transition: none;
    }
  </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:Inter, system-ui, sans-serif;font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.pointer-events-none{pointer-events:none}.fixed{position:fixed}.absolute{position:absolute}.relative{position:relative}.sticky{position:sticky}.inset-0{inset:0px}.left-4{left:1rem}.right-4{right:1rem}.top-0{top:0px}.z-20{z-index:20}.z-30{z-index:30}.z-50{z-index:50}.order-1{order:1}.order-2{order:2}.m-4{margin:1rem}.mx-auto{margin-left:auto;margin-right:auto}.mb-2{margin-bottom:0.5rem}.mb-4{margin-bottom:1rem}.mt-1{margin-top:0.25rem}.mt-1\.5{margin-top:0.375rem}.mt-2{margin-top:0.5rem}.mt-4{margin-top:1rem}.mt-20{margin-top:5rem}.inline-block{display:inline-block}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.aspect-\[3\/2\]{aspect-ratio:3/2}.aspect-\[3\/4\]{aspect-ratio:3/4}.h-1\.5{height:0.375rem}.h-10{height:2.5rem}.h-16{height:4rem}.h-2\.5{height:0.625rem}.h-3\.5{height:0.875rem}.h-4{height:1rem}.h-5{height:1.25rem}.h-8{height:2rem}.h-auto{height:auto}.h-full{height:100%}.max-h-\[82vh\]{max-height:82vh}.min-h-screen{min-height:100vh}.w-1\.5{width:0.375rem}.w-10{width:2.5rem}.w-16{width:4rem}.w-2\.5{width:0.625rem}.w-3\.5{width:0.875rem}.w-4{width:1rem}.w-5{width:1.25rem}.w-8{width:2rem}.w-auto{width:auto}.w-full{width:100%}.max-w-2xl{max-width:42rem}.max-w-3xl{max-width:48rem}.max-w-\[1600px\]{max-width:1600px}.max-w-full{max-width:100%}.max-w-md{max-width:28rem}.max-w-sm{max-width:24rem}.max-w-6xl{max-width:72rem}.flex-1{flex:1 1 0%}.shrink-0{flex-shrink:0}.cursor-pointer{cursor:pointer}.cursor-zoom-in{cursor:zoom-in}.select-none{-webkit-user-select:none;user-select:none}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.flex-col{flex-direction:column}.flex-wrap{flex-wrap:wrap}.items-start{align-items:flex-start}.items-center{align-items:center}.items-stretch{align-items:stretch}.justify-start{justify-content:flex-start}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-1{gap:0.25rem}.gap-1\.5{gap:0.375rem}.gap-2{gap:0.5rem}.gap-3{gap:0.75rem}.gap-4{gap:1rem}.overflow-hidden{overflow:hidden}.overflow-x-auto{overflow-x:auto}.rounded{border-radius:0.25rem}.rounded-2xl{border-radius:1rem}.rounded-3xl{border-radius:1.5rem}.rounded-\[1\.5px\]{border-radius:1.5px}.rounded-full{border-radius:9999px}.rounded-lg{border-radius:0.5rem}.rounded-xl{border-radius:0.75rem}.border{border-width:1px}.border-2{border-width:2px}.border-b{border-bottom-width:1px}.border-t{border-top-width:1px}.border-dashed{border-style:dashed}.border-amber-400\/30{border-color:rgb(251 191 36 / 0.3)}.border-amber-400\/40{border-color:rgb(251 191 36 / 0.4)}.border-amber-400\/70{border-color:rgb(251 191 36 / 0.7)}.border-current{border-color:currentColor}.border-hairline{border-color:rgba(255, 255, 255, 0.09)}.border-hairline\/60{border-color:rgba(255, 255, 255, 0.6)}.border-white\/10{border-color:rgb(255 255 255 / 0.1)}.border-white\/\[0\.08\]{border-color:rgb(255 255 255 / 0.08)}.bg-amber-400{--tw-bg-opacity:1;background-color:rgb(251 191 36 / var(--tw-bg-opacity, 1))}.bg-amber-400\/15{background-color:rgb(251 191 36 / 0.15)}.bg-amber-500\/15{background-color:rgb(245 158 11 / 0.15)}.bg-black\/80{background-color:rgb(0 0 0 / 0.8)}.bg-black\/95{background-color:rgb(0 0 0 / 0.95)}.bg-charcoal{--tw-bg-opacity:1;background-color:rgb(18 20 23 / var(--tw-bg-opacity, 1))}.bg-charcoal\/90{background-color:rgb(18 20 23 / 0.9)}.bg-obsidian{--tw-bg-opacity:1;background-color:rgb(11 12 14 / var(--tw-bg-opacity, 1))}.bg-obsidian\/80{background-color:rgb(11 12 14 / 0.8)}.bg-obsidian\/90{background-color:rgb(11 12 14 / 0.9)}.bg-slatecard{--tw-bg-opacity:1;background-color:rgb(24 27 32 / var(--tw-bg-opacity, 1))}.bg-white\/10{background-color:rgb(255 255 255 / 0.1)}.bg-white\/5{background-color:rgb(255 255 255 / 0.05)}.bg-zinc-100{--tw-bg-opacity:1;background-color:rgb(244 244 245 / var(--tw-bg-opacity, 1))}.bg-zinc-700\/80{background-color:rgb(63 63 70 / 0.8)}.object-contain{object-fit:contain}.p-0\.5{padding:0.125rem}.p-1\.5{padding:0.375rem}.p-3\.5{padding:0.875rem}.p-4{padding:1rem}.p-5{padding:1.25rem}.p-6{padding:1.5rem}.px-1\.5{padding-left:0.375rem;padding-right:0.375rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.px-2\.5{padding-left:0.625rem;padding-right:0.625rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-4{padding-left:1rem;padding-right:1rem}.py-0\.5{padding-top:0.125rem;padding-bottom:0.125rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-1\.5{padding-top:0.375rem;padding-bottom:0.375rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-24{padding-top:6rem;padding-bottom:6rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-4{padding-top:1rem;padding-bottom:1rem}.py-8{padding-top:2rem;padding-bottom:2rem}.pb-4{padding-bottom:1rem}.pt-2{padding-top:0.5rem}.pt-20{padding-top:5rem}.text-center{text-align:center}.font-mono{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace}.font-serif{font-family:Playfair Display, Georgia, serif}.text-2xl{font-size:1.5rem;line-height:2rem}.text-\[11px\]{font-size:11px}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.font-medium{font-weight:500}.tabular-nums{--tw-numeric-spacing:tabular-nums;font-variant-numeric:var(--tw-ordinal) var(--tw-slashed-zero) var(--tw-numeric-figure) var(--tw-numeric-spacing) var(--tw-numeric-fraction)}.text-amber-300{--tw-text-opacity:1;color:rgb(252 211 77 / var(--tw-text-opacity, 1))}.text-emerald-400{--tw-text-opacity:1;color:rgb(52 211 153 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.text-zinc-200{--tw-text-opacity:1;color:rgb(228 228 231 / var(--tw-text-opacity, 1))}.text-zinc-300{--tw-text-opacity:1;color:rgb(212 212 216 / var(--tw-text-opacity, 1))}.text-zinc-400{--tw-text-opacity:1;color:rgb(161 161 170 / var(--tw-text-opacity, 1))}.text-zinc-600{--tw-text-opacity:1;color:rgb(82 82 91 / var(--tw-text-opacity, 1))}.text-zinc-950{--tw-text-opacity:1;color:rgb(9 9 11 / var(--tw-text-opacity, 1))}.text-zinc-100{--tw-text-opacity:1;color:rgb(244 244 245 / var(--tw-text-opacity, 1))}.antialiased{-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-\[0_24px_80px_rgba\(0\2c 0\2c 0\2c 0\.9\)\]{--tw-shadow:0 24px 80px rgba(0,0,0,0.9);--tw-shadow-colored:0 24px 80px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.backdrop-blur-2xl{--tw-backdrop-blur:blur(40px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.backdrop-blur-md{--tw-backdrop-blur:blur(12px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.backdrop-blur-xl{--tw-backdrop-blur:blur(24px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.transition{transition-property:color, background-color, border-color, fill, stroke, opacity, box-shadow, transform, filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.selection\:bg-amber-400\/20 *::selection{background-color:rgb(251 191 36 / 0.2)}.selection\:text-amber-200 *::selection{--tw-text-opacity:1;color:rgb(253 230 138 / var(--tw-text-opacity, 1))}.selection\:bg-amber-400\/20::selection{background-color:rgb(251 191 36 / 0.2)}.selection\:text-amber-200::selection{--tw-text-opacity:1;color:rgb(253 230 138 / var(--tw-text-opacity, 1))}.hover\:bg-amber-300:hover{--tw-bg-opacity:1;background-color:rgb(252 211 77 / var(--tw-bg-opacity, 1))}.hover\:bg-amber-500\/25:hover{background-color:rgb(245 158 11 / 0.25)}.hover\:bg-white:hover{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.hover\:bg-white\/15:hover{background-color:rgb(255 255 255 / 0.15)}.hover\:bg-white\/20:hover{background-color:rgb(255 255 255 / 0.2)}.hover\:bg-zinc-800:hover{--tw-bg-opacity:1;background-color:rgb(39 39 42 / var(--tw-bg-opacity, 1))}.hover\:bg-zinc-800\/90:hover{background-color:rgb(39 39 42 / 0.9)}.hover\:bg-white\/5:hover{background-color:rgb(255 255 255 / 0.05)}.hover\:text-white:hover{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.hover\:text-zinc-200:hover{--tw-text-opacity:1;color:rgb(228 228 231 / var(--tw-text-opacity, 1))}.hover\:text-zinc-100:hover{--tw-text-opacity:1;color:rgb(244 244 245 / var(--tw-text-opacity, 1))}.focus\:outline-none:focus{outline:2px solid transparent;outline-offset:2px}.active\:scale-\[0\.98\]:active{--tw-scale-x:0.98;--tw-scale-y:0.98;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}@media (min-width: 640px){.sm\:order-1{order:1}.sm\:order-2{order:2}.sm\:col-span-4{grid-column:span 4 / span 4}.sm\:col-span-8{grid-column:span 8 / span 8}.sm\:inline{display:inline}.sm\:flex{display:flex}.sm\:inline-flex{display:inline-flex}.sm\:max-h-\[85vh\]{max-height:85vh}.sm\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.sm\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.sm\:grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.sm\:grid-cols-12{grid-template-columns:repeat(12, minmax(0, 1fr))}.sm\:grid-rows-2{grid-template-rows:repeat(2, minmax(0, 1fr))}.sm\:justify-center{justify-content:center}.sm\:gap-4{gap:1rem}.sm\:p-6{padding:1.5rem}.sm\:px-14{padding-left:3.5rem;padding-right:3.5rem}.sm\:px-6{padding-left:1.5rem;padding-right:1.5rem}.sm\:px-8{padding-left:2rem;padding-right:2rem}.sm\:py-12{padding-top:3rem;padding-bottom:3rem}.sm\:text-sm{font-size:0.875rem;line-height:1.25rem}}@media (min-width: 1024px){.lg\:px-8{padding-left:2rem;padding-right:2rem}}</style></head>
<body class="min-h-screen flex flex-col antialiased selection:bg-amber-400/20 selection:text-amber-200">

  <!-- Hidden file inputs for loading local images or folder -->
  <input type="file" id="file-input-multi" accept="image/*" multiple="" class="hidden">
  <input type="file" id="file-input-folder" accept="image/*" webkitdirectory="" directory="" multiple="" class="hidden">

  <!-- Top Header & Collection Toolbar -->
  <header class="sticky top-0 z-30 bg-obsidian/80 backdrop-blur-xl border-b border-hairline/60">
    <div class="max-w-[1600px] mx-auto px-4 sm:px-6 lg:px-8 py-3">
      <div class="flex flex-wrap items-center justify-between gap-3">
        <!-- Minimal Set Filter Pills -->
        <div id="category-pills" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar py-0.5" role="tablist" aria-label="Collection sets">
          <button type="button" data-category="All" class="cat-pill shrink-0 px-3 py-1 rounded-xl text-xs font-medium transition cursor-pointer bg-zinc-100 text-zinc-950">
            All
          </button>
        
          <button type="button" data-category="Set A" class="cat-pill shrink-0 px-3 py-1 rounded-xl text-xs font-medium transition cursor-pointer text-zinc-400 hover:text-zinc-100 hover:bg-white/5">
            Set A
          </button>
        
          <button type="button" data-category="Set B" class="cat-pill shrink-0 px-3 py-1 rounded-xl text-xs font-medium transition cursor-pointer text-zinc-400 hover:text-zinc-100 hover:bg-white/5">
            Set B
          </button>
        
          <button type="button" data-category="Set C" class="cat-pill shrink-0 px-3 py-1 rounded-xl text-xs font-medium transition cursor-pointer text-zinc-400 hover:text-zinc-100 hover:bg-white/5">
            Set C
          </button>
        
          <button type="button" data-category="Set D" class="cat-pill shrink-0 px-3 py-1 rounded-xl text-xs font-medium transition cursor-pointer text-zinc-400 hover:text-zinc-100 hover:bg-white/5">
            Set D
          </button>
        
          <button type="button" data-category="Set E" class="cat-pill shrink-0 px-3 py-1 rounded-xl text-xs font-medium transition cursor-pointer text-zinc-400 hover:text-zinc-100 hover:bg-white/5 text-zinc-100 bg-white/10">
            Set E
          </button>
        </div>

        <!-- Subtle Utility Controls -->
        <div class="flex items-center gap-2">
          <!-- Orientation Segmented Control -->
          <div class="inline-flex p-0.5 rounded-xl bg-charcoal/90 border border-hairline shrink-0" role="group" aria-label="Filter by orientation">
            <button type="button" data-orientation="all" class="orient-btn px-2.5 py-1 rounded-lg text-[11px] font-medium transition bg-zinc-700/80 text-white cursor-pointer">
              All
            </button>
            <button type="button" data-orientation="portrait" class="orient-btn inline-flex items-center gap-1 px-2.5 py-1 rounded-lg text-[11px] font-medium transition text-zinc-400 hover:text-zinc-200 cursor-pointer" title="Portrait only">
              <span class="inline-block w-1.5 h-2.5 border border-current rounded-[1.5px]"></span>
              <span class="hidden sm:inline">Portrait</span>
            </button>
            <button type="button" data-orientation="landscape" class="orient-btn inline-flex items-center gap-1 px-2.5 py-1 rounded-lg text-[11px] font-medium transition text-zinc-400 hover:text-zinc-200 cursor-pointer" title="Landscape only">
              <span class="inline-block w-2.5 h-1.5 border border-current rounded-[1.5px]"></span>
              <span class="hidden sm:inline">Landscape</span>
            </button>
          </div>

          <button id="btn-load-files" type="button" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-medium bg-zinc-100 text-zinc-950 hover:bg-white active:scale-[0.98] transition cursor-pointer" title="Load local image files">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"></path>
            </svg>
            <span>Load Images</span>
          </button>

          <button id="btn-load-folder" type="button" class="hidden sm:inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl text-xs font-medium bg-charcoal text-zinc-300 border border-hairline hover:bg-zinc-800/90 active:scale-[0.98] transition cursor-pointer" title="Load folder">
            <span>Folder</span>
          </button>

          <button id="btn-export-modal" type="button" class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-xl text-xs font-medium bg-charcoal text-zinc-300 border border-hairline hover:bg-zinc-800/90 active:scale-[0.98] transition cursor-pointer" title="Export standalone HTML or JSON">
            <span>Export</span>
          </button>

          <button id="btn-reset-demo" type="button" class="inline-flex items-center px-2.5 py-1.5 rounded-xl text-xs font-medium bg-amber-500/15 text-amber-300 border border-amber-400/30 hover:bg-amber-500/25 transition cursor-pointer">
            <span>Reset</span>
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- Drag-and-Drop Overlay for Desktop File Drops -->
  <div id="drop-overlay" class="fixed inset-0 z-50 hidden bg-obsidian/90 backdrop-blur-md border-2 border-dashed border-amber-400/70 m-4 rounded-3xl flex flex-col items-center justify-center text-center p-6 pointer-events-none">
    <div class="w-16 h-16 rounded-2xl bg-amber-400/15 border border-amber-400/40 flex items-center justify-center mb-4">
      <svg class="w-8 h-8 text-amber-300" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-8l-4-4m0 0L8 8m4-4v12"></path>
      </svg>
    </div>
    <h2 class="font-serif text-2xl text-white">Drop Your Images Anywhere</h2>
    <p class="text-sm text-zinc-400 mt-1.5 max-w-md">
      Release to load your portrait and landscape files into the gallery. Orientations and dimensions are detected automatically.
    </p>
  </div>

  <!-- Main Gallery Container -->
  <main class="flex-1 max-w-[1600px] w-full mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-12">

    <!-- Gallery Container (renders continuous vertical sequential sets) -->
    <section id="gallery-container" aria-label="Image Gallery">
        <div class="max-w-6xl mx-auto">
          
              <section id="set-section-Set-A" data-set-section="Set A" class="">
                <div class="set-editorial-flow">
                  
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 sm:gap-4">
            
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 0ms; " data-index="0" data-set-cat="Set A" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/3a6c86ed-17ec-450d-89b5-5d0b730cc2c7" alt="" loading="lazy" decoding="async">
        </article>
      
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 18ms; " data-index="1" data-set-cat="Set A" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/76d929eb-4be0-48b5-b449-9226a267f76a" alt="" loading="lazy" decoding="async">
        </article>
      
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 36ms; " data-index="2" data-set-cat="Set A" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/26e6ab02-8cc8-46cf-9f27-08add3f438c4" alt="" loading="lazy" decoding="async">
        </article>
      
          </div>
        
          <div class="grid grid-cols-1 sm:grid-cols-12 gap-3 sm:gap-4 items-stretch">
            <div class="sm:col-span-4 grid grid-cols-2 sm:grid-cols-1 sm:grid-rows-2 gap-3 sm:gap-4 order-2 sm:order-1">
              
        <article class="editorial-frame card-animate group cursor-zoom-in h-full" style="animation-delay: 54ms; aspect-ratio: 1750 / 2336;" data-index="3" data-set-cat="Set A" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/e512b9f5-9b34-44df-849b-de0e0c2f3051" alt="" loading="lazy" decoding="async">
        </article>
      
              
        <article class="editorial-frame card-animate group cursor-zoom-in h-full" style="animation-delay: 72ms; aspect-ratio: 1750 / 2336;" data-index="4" data-set-cat="Set A" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/d9b95802-a595-473a-accb-daa295b7c15c" alt="" loading="lazy" decoding="async">
        </article>
      
            </div>
            <div class="sm:col-span-8 order-1 sm:order-2">
              
        <article class="editorial-frame card-animate group cursor-zoom-in h-full" style="animation-delay: 90ms; aspect-ratio: 1752 / 2336;" data-index="5" data-set-cat="Set A" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/3afd7be2-53af-425d-90da-2305a444d070" alt="" loading="lazy" decoding="async">
        </article>
      
            </div>
          </div>
        
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 sm:gap-4">
            
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 108ms; " data-index="6" data-set-cat="Set A" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/a9e46a97-0517-49d4-a999-69c23d98955f" alt="" loading="lazy" decoding="async">
        </article>
      
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 126ms; " data-index="7" data-set-cat="Set A" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/8c045993-b454-4f2d-b2c4-f31f039d9e27" alt="" loading="lazy" decoding="async">
        </article>
      
          </div>
        
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 sm:gap-4">
            
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 144ms; " data-index="8" data-set-cat="Set A" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/486c5342-a36d-4e38-9138-74fee79249a6" alt="" loading="lazy" decoding="async">
        </article>
      
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 162ms; " data-index="9" data-set-cat="Set A" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/e7d05ba3-7637-4729-b57f-bbe25ee80fb5" alt="" loading="lazy" decoding="async">
        </article>
      
          </div>
        
                </div>
              </section>
            
              <section id="set-section-Set-B" data-set-section="Set B" class="mt-20 pt-20 border-t border-white/[0.08]">
                <div class="set-editorial-flow">
                  
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 sm:gap-4">
            
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/2]" style="animation-delay: 0ms; " data-index="10" data-set-cat="Set B" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/7e41cf36-38e3-4c6d-8a0d-f1d594a46d29" alt="" loading="lazy" decoding="async">
        </article>
      
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/2]" style="animation-delay: 18ms; " data-index="11" data-set-cat="Set B" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/8b7e3964-fcf4-4e69-8584-c543363ff81a" alt="" loading="lazy" decoding="async">
        </article>
      
          </div>
        
          <div class="w-full">
            
        <article class="editorial-frame card-animate group cursor-zoom-in w-full" style="animation-delay: 36ms; aspect-ratio: 2720 / 1530;" data-index="12" data-set-cat="Set B" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/67680269-b407-4221-86f6-1edf17fdccee" alt="" loading="lazy" decoding="async">
        </article>
      
          </div>
        
                </div>
              </section>
            
              <section id="set-section-Set-C" data-set-section="Set C" class="mt-20 pt-20 border-t border-white/[0.08]">
                <div class="set-editorial-flow">
                  
          <div class="grid grid-cols-1 sm:grid-cols-12 gap-3 sm:gap-4 items-stretch">
            <div class="sm:col-span-4 grid grid-cols-2 sm:grid-cols-1 sm:grid-rows-2 gap-3 sm:gap-4 order-2 sm:order-1">
              
        <article class="editorial-frame card-animate group cursor-zoom-in h-full" style="animation-delay: 0ms; aspect-ratio: 1752 / 2336;" data-index="13" data-set-cat="Set C" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/0d65bcdf-45b1-41e2-8ea9-2fb8973061a9" alt="" loading="lazy" decoding="async">
        </article>
      
              
        <article class="editorial-frame card-animate group cursor-zoom-in h-full" style="animation-delay: 18ms; aspect-ratio: 1752 / 2336;" data-index="14" data-set-cat="Set C" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/dc357f48-f7fa-49a3-bc64-c214b7f17f18" alt="" loading="lazy" decoding="async">
        </article>
      
            </div>
            <div class="sm:col-span-8 order-1 sm:order-2">
              
        <article class="editorial-frame card-animate group cursor-zoom-in h-full" style="animation-delay: 36ms; aspect-ratio: 1752 / 2336;" data-index="15" data-set-cat="Set C" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/45392aee-b51f-4f68-96b3-7acfd4386f58" alt="" loading="lazy" decoding="async">
        </article>
      
            </div>
          </div>
        
          <div class="grid grid-cols-1 sm:grid-cols-12 gap-3 sm:gap-4 items-stretch">
            <div class="sm:col-span-8">
              
        <article class="editorial-frame card-animate group cursor-zoom-in h-full" style="animation-delay: 54ms; aspect-ratio: 1752 / 2336;" data-index="16" data-set-cat="Set C" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/8717f4a6-e3f0-4906-a3e0-48f306f445f0" alt="" loading="lazy" decoding="async">
        </article>
      
            </div>
            <div class="sm:col-span-4 grid grid-cols-2 sm:grid-cols-1 sm:grid-rows-2 gap-3 sm:gap-4">
              
        <article class="editorial-frame card-animate group cursor-zoom-in h-full" style="animation-delay: 72ms; aspect-ratio: 1752 / 2336;" data-index="17" data-set-cat="Set C" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/85523fdb-59ee-48ba-be58-65eeaed6ce05" alt="" loading="lazy" decoding="async">
        </article>
      
              
        <article class="editorial-frame card-animate group cursor-zoom-in h-full" style="animation-delay: 90ms; aspect-ratio: 1752 / 2336;" data-index="18" data-set-cat="Set C" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/870ec78f-1a61-477e-bc10-23d41fdd2e14" alt="" loading="lazy" decoding="async">
        </article>
      
            </div>
          </div>
        
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 sm:gap-4">
            
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 108ms; " data-index="19" data-set-cat="Set C" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/4cea3a71-025c-4bc4-9f70-428adfc91ad6" alt="" loading="lazy" decoding="async">
        </article>
      
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 126ms; " data-index="20" data-set-cat="Set C" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/1390afc9-0029-4c07-9f04-eb64959b4bd0" alt="" loading="lazy" decoding="async">
        </article>
      
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 144ms; " data-index="21" data-set-cat="Set C" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/7bedef42-ef87-42d7-9b5a-ef9439060fa1" alt="" loading="lazy" decoding="async">
        </article>
      
          </div>
        
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 sm:gap-4">
            
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 162ms; " data-index="22" data-set-cat="Set C" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/184bf920-4358-44cc-923c-f11a54df90a7" alt="" loading="lazy" decoding="async">
        </article>
      
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 180ms; " data-index="23" data-set-cat="Set C" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/176c94d1-ca1e-4b71-9c26-924a943e477c" alt="" loading="lazy" decoding="async">
        </article>
      
          </div>
        
          <div class="w-full">
            
        <article class="editorial-frame card-animate group cursor-zoom-in w-full" style="animation-delay: 198ms; aspect-ratio: 1752 / 2336;" data-index="24" data-set-cat="Set C" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/c20be088-7077-4cd1-b541-d4c59029a389" alt="" loading="lazy" decoding="async">
        </article>
      
          </div>
        
                </div>
              </section>
            
              <section id="set-section-Set-D" data-set-section="Set D" class="mt-20 pt-20 border-t border-white/[0.08]">
                <div class="set-editorial-flow">
                  
          <div class="grid grid-cols-1 sm:grid-cols-12 gap-3 sm:gap-4 items-stretch">
            <div class="sm:col-span-8">
              
        <article class="editorial-frame card-animate group cursor-zoom-in h-full" style="animation-delay: 0ms; aspect-ratio: 1752 / 2336;" data-index="25" data-set-cat="Set D" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/9e7f84de-6476-404e-bfc6-366471b1bfd2" alt="" loading="lazy" decoding="async">
        </article>
      
            </div>
            <div class="sm:col-span-4 grid grid-cols-2 sm:grid-cols-1 sm:grid-rows-2 gap-3 sm:gap-4">
              
        <article class="editorial-frame card-animate group cursor-zoom-in h-full" style="animation-delay: 18ms; aspect-ratio: 1752 / 2336;" data-index="26" data-set-cat="Set D" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/5dd32d09-a7af-4da7-a7c5-0fff69a82e3d" alt="" loading="lazy" decoding="async">
        </article>
      
              
        <article class="editorial-frame card-animate group cursor-zoom-in h-full" style="animation-delay: 36ms; aspect-ratio: 1752 / 2336;" data-index="27" data-set-cat="Set D" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/d5a6828e-014c-4a88-92be-d9abf0aeb5e6" alt="" loading="lazy" decoding="async">
        </article>
      
            </div>
          </div>
        
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 sm:gap-4">
            
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 54ms; " data-index="28" data-set-cat="Set D" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/9abbd38c-8b0b-4224-b46b-56eda164c36d" alt="" loading="lazy" decoding="async">
        </article>
      
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 72ms; " data-index="29" data-set-cat="Set D" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/73035586-8b24-4cc4-9343-09c8a04eb76f" alt="" loading="lazy" decoding="async">
        </article>
      
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/4]" style="animation-delay: 90ms; " data-index="30" data-set-cat="Set D" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/863cb972-a490-4c14-902e-e76b9ad43997" alt="" loading="lazy" decoding="async">
        </article>
      
          </div>
        
                </div>
              </section>
            
              <section id="set-section-Set-E" data-set-section="Set E" class="mt-20 pt-20 border-t border-white/[0.08]">
                <div class="set-editorial-flow">
                  
          <div class="w-full">
            
        <article class="editorial-frame card-animate group cursor-zoom-in max-h-[82vh]" style="animation-delay: 0ms; aspect-ratio: 2720 / 1530;" data-index="31" data-set-cat="Set E" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/b06ceb35-f3ce-435e-a28f-814716f52781" alt="" loading="lazy" decoding="async">
        </article>
      
          </div>
        
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 sm:gap-4">
            
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/2]" style="animation-delay: 18ms; " data-index="32" data-set-cat="Set E" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/b4c5c1cf-eeef-4955-8fef-591b457a37de" alt="" loading="lazy" decoding="async">
        </article>
      
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/2]" style="animation-delay: 36ms; " data-index="33" data-set-cat="Set E" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/2561b900-f516-453b-8499-605514ffc8ee" alt="" loading="lazy" decoding="async">
        </article>
      
          </div>
        
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 sm:gap-4">
            
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/2]" style="animation-delay: 54ms; " data-index="34" data-set-cat="Set E" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/9312b6f7-f5da-4522-93ec-87e4b09bd79c" alt="" loading="lazy" decoding="async">
        </article>
      
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/2]" style="animation-delay: 72ms; " data-index="35" data-set-cat="Set E" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/0a1a275e-1974-4281-b56c-c800a9b3d87c" alt="" loading="lazy" decoding="async">
        </article>
      
        <article class="editorial-frame card-animate group cursor-zoom-in aspect-[3/2]" style="animation-delay: 90ms; " data-index="36" data-set-cat="Set E" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/c74024b7-6342-4572-89d2-fb0280cad031" alt="" loading="lazy" decoding="async">
        </article>
      
          </div>
        
          <div class="w-full">
            
        <article class="editorial-frame card-animate group cursor-zoom-in w-full" style="animation-delay: 108ms; aspect-ratio: 2720 / 1530;" data-index="37" data-set-cat="Set E" tabindex="0" role="button" aria-label="Inspect image">
          <img src="blob:https://679xe7n5jl201f7nwtyx7bpax7aknj48vzqahsxk7xe1yc3n2e-h1039199418.scf.usercontent.goog/c75dbd6a-7b34-4e1b-90ea-f2b6c2271aee" alt="" loading="lazy" decoding="async">
        </article>
      
          </div>
        
                </div>
              </section>
            
        </div>
      </section>

    <!-- Empty Filter State -->
    <div id="empty-state" class="hidden py-24 text-center max-w-sm mx-auto">
      <p class="text-sm text-zinc-400">No images match this filter.</p>
      <button id="btn-reset-filters" type="button" class="mt-4 px-4 py-2 rounded-xl text-xs font-medium bg-zinc-100 text-zinc-950 hover:bg-white transition cursor-pointer">
        Show All
      </button>
    </div>

  </main>

  <!-- Minimal Darkroom Footer -->
  <footer class="py-8 px-4 sm:px-6 lg:px-8 text-[11px] text-zinc-600 text-center">
    <span>Click any image to inspect · Arrow keys or swipe to step · Double-tap or pinch to zoom</span>
  </footer>

  <!-- Fullscreen Lightbox Modal -->
  <div id="lightbox" class="fixed inset-0 z-50 hidden bg-black/95 backdrop-blur-2xl flex flex-col justify-between select-none" role="dialog" aria-modal="true" aria-label="Image Viewer">
    <!-- Top Lightbox Bar (Minimal) -->
    <div class="relative z-20 flex items-center justify-between px-4 sm:px-6 py-4">
      <span id="lb-counter" class="text-xs font-medium tabular-nums text-zinc-400">
        1 / 38
      </span>

      <div class="flex items-center gap-2">
        <!-- Zoom Toggle Button -->
        <button id="lb-zoom-btn" type="button" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-xl text-xs font-medium bg-white/10 hover:bg-white/20 text-zinc-200 transition cursor-pointer" title="Toggle Zoom (Z or Double-tap)">
          <span id="lb-zoom-label">Zoom</span>
        </button>

        <!-- Close Lightbox Button -->
        <button id="lb-close-btn" type="button" class="inline-flex items-center justify-center w-8 h-8 rounded-xl bg-white/10 hover:bg-white/20 text-zinc-200 transition cursor-pointer" aria-label="Close viewer" title="Close (Esc)">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"></path>
          </svg>
        </button>
      </div>
    </div>

    <!-- Center Stage (Interactive Swipe / Pinch / Pan Canvas) -->
    <div id="lb-stage" class="relative flex-1 flex items-center justify-center overflow-hidden px-2 sm:px-14">
      
      <!-- Desktop Previous Arrow -->
      <button id="lb-prev-btn" type="button" class="hidden sm:flex absolute left-4 z-20 w-10 h-10 rounded-full bg-white/5 hover:bg-white/15 border border-white/10 text-zinc-200 items-center justify-center transition backdrop-blur-md cursor-pointer" aria-label="Previous image" title="Previous (←)">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"></path>
        </svg>
      </button>

      <!-- Active Image Wrapper -->
      <div class="w-full h-full flex items-center justify-center">
        <img id="lightbox-img" src="" alt="" draggable="false" class="max-w-full max-h-[82vh] sm:max-h-[85vh] w-auto h-auto object-contain rounded-lg shadow-[0_24px_80px_rgba(0,0,0,0.9)]">
      </div>

      <!-- Desktop Next Arrow -->
      <button id="lb-next-btn" type="button" class="hidden sm:flex absolute right-4 z-20 w-10 h-10 rounded-full bg-white/5 hover:bg-white/15 border border-white/10 text-zinc-200 items-center justify-center transition backdrop-blur-md cursor-pointer" aria-label="Next image" title="Next (→)">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"></path>
        </svg>
      </button>

    </div>

    <!-- Minimal Bottom Filmstrip -->
    <div class="relative z-20 px-4 sm:px-8 pb-4 pt-2">
      <div id="lb-filmstrip" class="max-w-3xl mx-auto flex items-center justify-start sm:justify-center gap-1.5 overflow-x-auto no-scrollbar">
        <!-- Populated dynamically with sequence thumbnails -->
      </div>
    </div>
  </div>

  <!-- Export Manifest / Self-Contained HTML Config Modal -->
  <div id="export-modal" class="fixed inset-0 z-50 bg-black/80 backdrop-blur-md flex items-center justify-center p-4">
    <div class="bg-charcoal border border-hairline rounded-2xl max-w-2xl w-full p-5 sm:p-6 shadow-2xl">
      <div class="flex items-start justify-between gap-4 pb-4 border-b border-hairline">
        <div>
          <h3 class="font-serif text-xl text-white">Export Gallery Package</h3>
          <p class="text-xs sm:text-sm text-zinc-400 mt-1">
            Download a standalone <code class="text-amber-300 bg-obsidian px-1.5 py-0.5 rounded">index.html</code> pre-configured with your exact Set &amp; Sequence order (place alongside an <code class="text-zinc-200">images/</code> folder), or copy the JSON manifest.
          </p>
        </div>
        <button id="btn-close-export" type="button" class="text-zinc-400 hover:text-white p-1.5 rounded-lg cursor-pointer">
          ✕
        </button>
      </div>

      <div class="mt-4">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
          <span id="export-summary" class="text-xs text-zinc-400">38 ordered items · Ready for hosting</span>
          <div class="flex flex-wrap items-center gap-2">
            <button id="btn-download-html" type="button" class="px-3 py-1.5 rounded-lg text-xs font-medium bg-amber-400 text-zinc-950 hover:bg-amber-300 transition cursor-pointer">
              Download Standalone HTML
            </button>
            <button id="btn-copy-manifest" type="button" class="px-3 py-1.5 rounded-lg text-xs font-medium bg-zinc-100 text-zinc-950 hover:bg-white transition cursor-pointer">
              Copy JSON
            </button>
            <button id="btn-download-manifest" type="button" class="px-3 py-1.5 rounded-lg text-xs font-medium bg-slatecard border border-hairline text-zinc-200 hover:bg-zinc-800 transition cursor-pointer">
              Download .json
            </button>
          </div>
        </div>
        <textarea id="export-textarea" readonly="" rows="12" class="w-full rounded-xl bg-obsidian border border-hairline p-3.5 font-mono text-xs text-zinc-300 focus:outline-none"></textarea>
        <p id="copy-feedback" class="text-xs text-emerald-400 mt-2 h-4"></p>
      </div>
    </div>
  </div>

  <script>
    /**
     * ============================================================================
     * 1. FILENAME PARSER, NATURAL SORTER & DEMO COLLECTION (A1–D8 = 38 FRAMES)
     * ============================================================================
     * Supports filenames with a set letter prefix and sequence number, such as:
     *   A1.jpg, A2.jpg, A10.jpg, B01.png, A-3.webp, SetA_4.jpg, AA1.jpg
     */

    const EMBEDDED_GALLERY_ITEMS = [
  {
    "id": "item-1",
    "fileName": "A1.jpg",
    "set": "A",
    "seq": 1,
    "badge": "A · 01",
    "title": "A1",
    "category": "Set A",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/A1.jpg"
  },
  {
    "id": "item-2",
    "fileName": "A2.jpg",
    "set": "A",
    "seq": 2,
    "badge": "A · 02",
    "title": "A2",
    "category": "Set A",
    "orientation": "portrait",
    "width": 1750,
    "height": 2336,
    "ratioLabel": "0.75:1",
    "description": "",
    "src": "./images/A2.jpg"
  },
  {
    "id": "item-3",
    "fileName": "A3.jpg",
    "set": "A",
    "seq": 3,
    "badge": "A · 03",
    "title": "A3",
    "category": "Set A",
    "orientation": "portrait",
    "width": 1750,
    "height": 2336,
    "ratioLabel": "0.75:1",
    "description": "",
    "src": "./images/A3.jpg"
  },
  {
    "id": "item-4",
    "fileName": "A4.jpg",
    "set": "A",
    "seq": 4,
    "badge": "A · 04",
    "title": "A4",
    "category": "Set A",
    "orientation": "portrait",
    "width": 1750,
    "height": 2336,
    "ratioLabel": "0.75:1",
    "description": "",
    "src": "./images/A4.jpg"
  },
  {
    "id": "item-5",
    "fileName": "A5.jpg",
    "set": "A",
    "seq": 5,
    "badge": "A · 05",
    "title": "A5",
    "category": "Set A",
    "orientation": "portrait",
    "width": 1750,
    "height": 2336,
    "ratioLabel": "0.75:1",
    "description": "",
    "src": "./images/A5.jpg"
  },
  {
    "id": "item-6",
    "fileName": "A6.jpg",
    "set": "A",
    "seq": 6,
    "badge": "A · 06",
    "title": "A6",
    "category": "Set A",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/A6.jpg"
  },
  {
    "id": "item-7",
    "fileName": "A7.jpg",
    "set": "A",
    "seq": 7,
    "badge": "A · 07",
    "title": "A7",
    "category": "Set A",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/A7.jpg"
  },
  {
    "id": "item-8",
    "fileName": "A8.jpg",
    "set": "A",
    "seq": 8,
    "badge": "A · 08",
    "title": "A8",
    "category": "Set A",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/A8.jpg"
  },
  {
    "id": "item-9",
    "fileName": "A9.jpg",
    "set": "A",
    "seq": 9,
    "badge": "A · 09",
    "title": "A9",
    "category": "Set A",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/A9.jpg"
  },
  {
    "id": "item-10",
    "fileName": "A10.png",
    "set": "A",
    "seq": 10,
    "badge": "A · 10",
    "title": "A10",
    "category": "Set A",
    "orientation": "portrait",
    "width": 1760,
    "height": 2352,
    "ratioLabel": "0.75:1",
    "description": "",
    "src": "./images/A10.png"
  },
  {
    "id": "item-11",
    "fileName": "B1.jpg",
    "set": "B",
    "seq": 1,
    "badge": "B · 01",
    "title": "B1",
    "category": "Set B",
    "orientation": "landscape",
    "width": 2720,
    "height": 1530,
    "ratioLabel": "16:9",
    "description": "",
    "src": "./images/B1.jpg"
  },
  {
    "id": "item-12",
    "fileName": "B2.jpg",
    "set": "B",
    "seq": 2,
    "badge": "B · 02",
    "title": "B2",
    "category": "Set B",
    "orientation": "landscape",
    "width": 2720,
    "height": 1530,
    "ratioLabel": "16:9",
    "description": "",
    "src": "./images/B2.jpg"
  },
  {
    "id": "item-13",
    "fileName": "B3.jpg",
    "set": "B",
    "seq": 3,
    "badge": "B · 03",
    "title": "B3",
    "category": "Set B",
    "orientation": "landscape",
    "width": 2720,
    "height": 1530,
    "ratioLabel": "16:9",
    "description": "",
    "src": "./images/B3.jpg"
  },
  {
    "id": "item-14",
    "fileName": "C1.jpg",
    "set": "C",
    "seq": 1,
    "badge": "C · 01",
    "title": "C1",
    "category": "Set C",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/C1.jpg"
  },
  {
    "id": "item-15",
    "fileName": "C2.jpg",
    "set": "C",
    "seq": 2,
    "badge": "C · 02",
    "title": "C2",
    "category": "Set C",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/C2.jpg"
  },
  {
    "id": "item-16",
    "fileName": "C3.jpg",
    "set": "C",
    "seq": 3,
    "badge": "C · 03",
    "title": "C3",
    "category": "Set C",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/C3.jpg"
  },
  {
    "id": "item-17",
    "fileName": "C4.jpg",
    "set": "C",
    "seq": 4,
    "badge": "C · 04",
    "title": "C4",
    "category": "Set C",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/C4.jpg"
  },
  {
    "id": "item-18",
    "fileName": "C5.jpg",
    "set": "C",
    "seq": 5,
    "badge": "C · 05",
    "title": "C5",
    "category": "Set C",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/C5.jpg"
  },
  {
    "id": "item-19",
    "fileName": "C6.jpg",
    "set": "C",
    "seq": 6,
    "badge": "C · 06",
    "title": "C6",
    "category": "Set C",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/C6.jpg"
  },
  {
    "id": "item-20",
    "fileName": "C7.jpg",
    "set": "C",
    "seq": 7,
    "badge": "C · 07",
    "title": "C7",
    "category": "Set C",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/C7.jpg"
  },
  {
    "id": "item-21",
    "fileName": "C8.jpg",
    "set": "C",
    "seq": 8,
    "badge": "C · 08",
    "title": "C8",
    "category": "Set C",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/C8.jpg"
  },
  {
    "id": "item-22",
    "fileName": "C9.jpg",
    "set": "C",
    "seq": 9,
    "badge": "C · 09",
    "title": "C9",
    "category": "Set C",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/C9.jpg"
  },
  {
    "id": "item-23",
    "fileName": "C10.jpg",
    "set": "C",
    "seq": 10,
    "badge": "C · 10",
    "title": "C10",
    "category": "Set C",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/C10.jpg"
  },
  {
    "id": "item-24",
    "fileName": "C11.jpg",
    "set": "C",
    "seq": 11,
    "badge": "C · 11",
    "title": "C11",
    "category": "Set C",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/C11.jpg"
  },
  {
    "id": "item-25",
    "fileName": "C12.jpg",
    "set": "C",
    "seq": 12,
    "badge": "C · 12",
    "title": "C12",
    "category": "Set C",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/C12.jpg"
  },
  {
    "id": "item-26",
    "fileName": "D1.jpg",
    "set": "D",
    "seq": 1,
    "badge": "D · 01",
    "title": "D1",
    "category": "Set D",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/D1.jpg"
  },
  {
    "id": "item-27",
    "fileName": "D2.jpg",
    "set": "D",
    "seq": 2,
    "badge": "D · 02",
    "title": "D2",
    "category": "Set D",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/D2.jpg"
  },
  {
    "id": "item-28",
    "fileName": "D3.jpeg",
    "set": "D",
    "seq": 3,
    "badge": "D · 03",
    "title": "D3",
    "category": "Set D",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/D3.jpeg"
  },
  {
    "id": "item-29",
    "fileName": "D4.jpeg",
    "set": "D",
    "seq": 4,
    "badge": "D · 04",
    "title": "D4",
    "category": "Set D",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/D4.jpeg"
  },
  {
    "id": "item-30",
    "fileName": "D5.jpeg",
    "set": "D",
    "seq": 5,
    "badge": "D · 05",
    "title": "D5",
    "category": "Set D",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/D5.jpeg"
  },
  {
    "id": "item-31",
    "fileName": "D6.jpeg",
    "set": "D",
    "seq": 6,
    "badge": "D · 06",
    "title": "D6",
    "category": "Set D",
    "orientation": "portrait",
    "width": 1752,
    "height": 2336,
    "ratioLabel": "3:4",
    "description": "",
    "src": "./images/D6.jpeg"
  },
  {
    "id": "item-32",
    "fileName": "E1.jpeg",
    "set": "E",
    "seq": 1,
    "badge": "E · 01",
    "title": "E1",
    "category": "Set E",
    "orientation": "landscape",
    "width": 2720,
    "height": 1530,
    "ratioLabel": "16:9",
    "description": "",
    "src": "./images/E1.jpeg"
  },
  {
    "id": "item-33",
    "fileName": "E2.jpg",
    "set": "E",
    "seq": 2,
    "badge": "E · 02",
    "title": "E2",
    "category": "Set E",
    "orientation": "landscape",
    "width": 2720,
    "height": 1530,
    "ratioLabel": "16:9",
    "description": "",
    "src": "./images/E2.jpg"
  },
  {
    "id": "item-34",
    "fileName": "E3.jpeg",
    "set": "E",
    "seq": 3,
    "badge": "E · 03",
    "title": "E3",
    "category": "Set E",
    "orientation": "landscape",
    "width": 2720,
    "height": 1530,
    "ratioLabel": "16:9",
    "description": "",
    "src": "./images/E3.jpeg"
  },
  {
    "id": "item-35",
    "fileName": "E4.jpeg",
    "set": "E",
    "seq": 4,
    "badge": "E · 04",
    "title": "E4",
    "category": "Set E",
    "orientation": "landscape",
    "width": 2720,
    "height": 1530,
    "ratioLabel": "16:9",
    "description": "",
    "src": "./images/E4.jpeg"
  },
  {
    "id": "item-36",
    "fileName": "E5.jpeg",
    "set": "E",
    "seq": 5,
    "badge": "E · 05",
    "title": "E5",
    "category": "Set E",
    "orientation": "landscape",
    "width": 2720,
    "height": 1530,
    "ratioLabel": "16:9",
    "description": "",
    "src": "./images/E5.jpeg"
  },
  {
    "id": "item-37",
    "fileName": "E6.png",
    "set": "E",
    "seq": 6,
    "badge": "E · 06",
    "title": "E6",
    "category": "Set E",
    "orientation": "landscape",
    "width": 1895,
    "height": 1080,
    "ratioLabel": "1.75:1",
    "description": "",
    "src": "./images/E6.png"
  },
  {
    "id": "item-38",
    "fileName": "E7.jpg",
    "set": "E",
    "seq": 7,
    "badge": "E · 07",
    "title": "E7",
    "category": "Set E",
    "orientation": "landscape",
    "width": 2720,
    "height": 1530,
    "ratioLabel": "16:9",
    "description": "",
    "src": "./images/E7.jpg"
  }
]; // Replaced automatically when using "Download Standalone HTML"

    const DEMO_SETS = [
      { code: 'A', name: 'Set A · Coastal Light', count: 10, paletteIdx: 0 },
      { code: 'B', name: 'Set B · Studio Portraits', count: 10, paletteIdx: 1 },
      { code: 'C', name: 'Set C · Urban Geometry', count: 10, paletteIdx: 3 },
      { code: 'D', name: 'Set D · Nocturne Studies', count: 8, paletteIdx: 4 }
    ];

    /**
     * Extracts { set, seq, badge, category, displayTitle } from a filename.
     * Examples:
     *   "A1.jpg"      -> set: "A", seq: 1,  badge: "A · 01", category: "Set A"
     *   "A10.png"     -> set: "A", seq: 10, badge: "A · 10", category: "Set A"
     *   "SetB_04.jpg" -> set: "B", seq: 4,  badge: "B · 04", category: "Set B"
     *   "AA-2.webp"   -> set: "AA", seq: 2, badge: "AA · 02", category: "Set AA"
     */
    function parseSetAndSequence(fileName) {
      const baseName = String(fileName || '').replace(/\.[^/.]+$/, '').trim();

      // Match optional "set" word, followed by 1-4 letters, optional separator (-, _, space), and digits
      const match = baseName.match(/^(?:set[\s_-]*)?([a-zA-Z]{1,4})[\s_-]*(\d+)(?:[\s_-]+(.*))?$/i);

      if (match) {
        const setCode = match[1].toUpperCase();
        const seqNum = parseInt(match[2], 10);
        const extraLabel = match[3] ? match[3].replace(/[-_]+/g, ' ').trim() : '';
        const paddedSeq = String(seqNum).padStart(2, '0');
        const badge = `${setCode} · ${paddedSeq}`;
        const category = `Set ${setCode}`;
        const title = extraLabel
          ? `${setCode}${seqNum} — ${extraLabel.replace(/\b\w/g, c => c.toUpperCase())}`
          : `${setCode}${seqNum}`;

        return {
          hasSequence: true,
          set: setCode,
          seq: seqNum,
          badge,
          category,
          title
        };
      }

      // Fallback for files that do not start with a letter+number pattern
      const cleanTitle = baseName
        .replace(/[-_]+/g, ' ')
        .replace(/\b\w/g, c => c.toUpperCase())
        .trim() || 'Untitled Frame';

      return {
        hasSequence: false,
        set: 'OTHER',
        seq: Number.MAX_SAFE_INTEGER,
        badge: 'Archive',
        category: 'Unsequenced',
        title: cleanTitle
      };
    }

    /**
     * Natural comparator:
     * 1. Sequenced items come before unsequenced items
     * 2. Alphabetical by `set` (A before B, AA after Z or standard localeCompare)
     * 3. Numeric ascending by `seq` (A2 before A10)
     * 4. Natural numeric filename tie-breaker
     */
    function compareGalleryItems(a, b) {
      if (a.hasSequence && !b.hasSequence) return -1;
      if (!a.hasSequence && b.hasSequence) return 1;

      if (a.hasSequence && b.hasSequence) {
        if (a.set !== b.set) {
          return a.set.localeCompare(b.set, undefined, { sensitivity: 'base' });
        }
        if (a.seq !== b.seq) {
          return a.seq - b.seq;
        }
      }

      return (a.fileName || a.title).localeCompare(b.fileName || b.title, undefined, {
        numeric: true,
        sensitivity: 'base'
      });
    }

    // Curated aspect ratios mixing standard portrait (2:3, 3:4, 4:5, 9:16)
    // and landscape (3:2, 4:3, 16:9, 21:9) formats
    const ASPECT_PRESETS = [
      { w: 900, h: 1200, ratioLabel: '3:4', orientation: 'portrait' },
      { w: 1440, h: 960, ratioLabel: '3:2', orientation: 'landscape' },
      { w: 880, h: 1320, ratioLabel: '2:3', orientation: 'portrait' },
      { w: 1600, h: 900, ratioLabel: '16:9', orientation: 'landscape' },
      { w: 960, h: 1200, ratioLabel: '4:5', orientation: 'portrait' },
      { w: 1280, h: 960, ratioLabel: '4:3', orientation: 'landscape' },
      { w: 810, h: 1440, ratioLabel: '9:16', orientation: 'portrait' },
      { w: 1680, h: 840, ratioLabel: '2:1', orientation: 'landscape' }
    ];

    const PALETTES = [
      { bg1: '#1b263b', bg2: '#0d1b2a', accent: '#e0a96d', sub: '#778da9', style: 'horizon' },
      { bg1: '#2b1d2e', bg2: '#140d17', accent: '#f28482', sub: '#84a59d', style: 'portrait_arch' },
      { bg1: '#182825', bg2: '#0c1412', accent: '#80ed99', sub: '#57cc99', style: 'botanical' },
      { bg1: '#272324', bg2: '#121011', accent: '#f6bd60', sub: '#f5cac3', style: 'geometry' },
      { bg1: '#101935', bg2: '#070b19', accent: '#56cfe1', sub: '#72efdd', style: 'nocturne' }
    ];

    /**
     * Generates crisp procedural canvas artwork data URLs at authentic portrait
     * and landscape dimensions stamped with the Set + Sequence code (e.g. A1, B4).
     */
    function createDemoArtworkDataUrl(globalIdx, codeLabel, preset, palette) {
      const scale = 0.5;
      const w = Math.round(preset.w * scale);
      const h = Math.round(preset.h * scale);

      const canvas = document.createElement('canvas');
      canvas.width = w;
      canvas.height = h;
      const ctx = canvas.getContext('2d');

      const grad = ctx.createLinearGradient(0, 0, w * 0.35, h);
      grad.addColorStop(0, palette.bg1);
      grad.addColorStop(1, palette.bg2);
      ctx.fillStyle = grad;
      ctx.fillRect(0, 0, w, h);

      let seed = (globalIdx + 1) * 9301 + 49297;
      const rand = () => {
        seed = (seed * 16807) % 2147483647;
        return (seed - 1) / 2147483646;
      };

      ctx.save();
      if (palette.style === 'horizon') {
        const horizonY = h * (0.48 + (rand() - 0.5) * 0.16);
        ctx.beginPath();
        ctx.arc(w * (0.3 + rand() * 0.4), horizonY - h * 0.1, Math.min(w, h) * 0.11, 0, Math.PI * 2);
        ctx.fillStyle = palette.accent + 'cc';
        ctx.fill();

        for (let layer = 0; layer < 3; layer++) {
          ctx.beginPath();
          ctx.moveTo(0, h);
          const base = horizonY + layer * (h * 0.08);
          for (let x = 0; x <= w; x += w / 10) {
            const offset = Math.sin(x * 0.008 + globalIdx + layer * 1.7) * (h * 0.045);
            ctx.lineTo(x, base + offset);
          }
          ctx.lineTo(w, h);
          ctx.closePath();
          ctx.fillStyle = layer === 2 ? '#090b0e' : palette.sub + (layer === 0 ? '33' : '22');
          ctx.fill();
        }
      } else if (palette.style === 'portrait_arch') {
        const archW = w * 0.56;
        const archH = h * 0.68;
        const archX = (w - archW) / 2;
        const archY = h * 0.16;

        ctx.beginPath();
        ctx.arc(w / 2, archY + archW / 2, archW / 2, Math.PI, 0);
        ctx.lineTo(archX + archW, archY + archH);
        ctx.lineTo(archX, archY + archH);
        ctx.closePath();
        ctx.fillStyle = palette.accent + '28';
        ctx.fill();
        ctx.lineWidth = 1.5;
        ctx.strokeStyle = palette.accent + '66';
        ctx.stroke();

        ctx.beginPath();
        ctx.arc(w / 2, h * 0.43, Math.min(w, h) * 0.095, 0, Math.PI * 2);
        ctx.fillStyle = palette.accent + 'bb';
        ctx.fill();

        ctx.beginPath();
        ctx.ellipse(w / 2, h * 0.72, archW * 0.36, h * 0.18, 0, Math.PI, 0);
        ctx.fillStyle = palette.sub + '66';
        ctx.fill();
      } else if (palette.style === 'geometry') {
        ctx.fillStyle = palette.accent + '22';
        ctx.beginPath();
        ctx.moveTo(w * 0.15, 0);
        ctx.lineTo(w * 0.85, 0);
        ctx.lineTo(w * 0.55, h);
        ctx.lineTo(0, h * 0.75);
        ctx.closePath();
        ctx.fill();

        ctx.strokeStyle = palette.accent + '88';
        ctx.lineWidth = 1.5;
        ctx.strokeRect(w * 0.18, h * 0.18, w * 0.64, h * 0.64);

        ctx.beginPath();
        ctx.moveTo(w * 0.18, h * 0.82);
        ctx.lineTo(w * 0.82, h * 0.18);
        ctx.strokeStyle = palette.sub + '77';
        ctx.stroke();
      } else {
        for (let i = 0; i < 18; i++) {
          const bx = rand() * w;
          const by = rand() * h * 0.65;
          const r = 4 + rand() * 24;
          const glow = ctx.createRadialGradient(bx, by, 1, bx, by, r);
          glow.addColorStop(0, (i % 2 === 0 ? palette.accent : palette.sub) + 'aa');
          glow.addColorStop(1, 'transparent');
          ctx.fillStyle = glow;
          ctx.beginPath();
          ctx.arc(bx, by, r, 0, Math.PI * 2);
          ctx.fill();
        }
        ctx.strokeStyle = palette.accent + '44';
        ctx.lineWidth = 1.5;
        for (let y = h * 0.68; y < h * 0.94; y += 9) {
          ctx.beginPath();
          const lineW = w * (0.2 + rand() * 0.5);
          const startX = (w - lineW) * rand();
          ctx.moveTo(startX, y);
          ctx.lineTo(startX + lineW, y);
          ctx.stroke();
        }
      }
      ctx.restore();

      ctx.strokeStyle = 'rgba(255,255,255,0.08)';
      ctx.lineWidth = 1;
      ctx.strokeRect(12, 12, w - 24, h - 24);

      return canvas.toDataURL('image/jpeg', 0.88);
    }

    function buildDemoCollection() {
      if (Array.isArray(EMBEDDED_GALLERY_ITEMS) && EMBEDDED_GALLERY_ITEMS.length > 0) {
        return EMBEDDED_GALLERY_ITEMS.map(item => {
          const parsed = parseSetAndSequence(item.fileName || item.title);
          return { ...parsed, ...item };
        }).sort(compareGalleryItems);
      }

      const items = [];
      let globalIdx = 0;

      for (const setDef of DEMO_SETS) {
        for (let seq = 1; seq <= setDef.count; seq++) {
          const fileName = `${setDef.code}${seq}.jpg`;
          const parsed = parseSetAndSequence(fileName);
          const preset = ASPECT_PRESETS[(globalIdx + seq) % ASPECT_PRESETS.length];
          const palette = PALETTES[setDef.paletteIdx];

          items.push({
            id: `demo-${setDef.code}${seq}`,
            fileName,
            hasSequence: parsed.hasSequence,
            set: parsed.set,
            seq: parsed.seq,
            badge: parsed.badge,
            category: parsed.category,
            title: `${setDef.code}${seq}`,
            orientation: preset.orientation,
            width: preset.w,
            height: preset.h,
            ratioLabel: preset.ratioLabel,
            description: '',
            src: createDemoArtworkDataUrl(globalIdx, `${setDef.code}${seq}`, preset, palette)
          });
          globalIdx++;
        }
      }

      return items.sort(compareGalleryItems);
    }

    /**
     * ============================================================================
     * 2. APPLICATION STATE
     * ============================================================================
     */
    const state = {
      allItems: [],
      filteredItems: [],
      activeCategory: 'All',
      activeOrientation: 'all', // 'all' | 'portrait' | 'landscape'
      setBlueprints: new Map(),
      isUserLoaded: false,
      lightboxIndex: -1,
      isZoomed: false,
      panX: 0,
      panY: 0,
      scale: 1
    };

    /**
     * ============================================================================
     * 3. DOM REFERENCES
     * ============================================================================
     */
    const els = {
      galleryContainer: document.getElementById('gallery-container'),
      categoryPills: document.getElementById('category-pills'),
      orientBtns: document.querySelectorAll('.orient-btn'),
      emptyState: document.getElementById('empty-state'),
      btnResetFilters: document.getElementById('btn-reset-filters'),

      // Local File Loader
      fileInputMulti: document.getElementById('file-input-multi'),
      fileInputFolder: document.getElementById('file-input-folder'),
      btnLoadFiles: document.getElementById('btn-load-files'),
      btnLoadFolder: document.getElementById('btn-load-folder'),
      btnResetDemo: document.getElementById('btn-reset-demo'),
      dropOverlay: document.getElementById('drop-overlay'),

      // Lightbox
      lightbox: document.getElementById('lightbox'),
      lbStage: document.getElementById('lb-stage'),
      lbImg: document.getElementById('lightbox-img'),
      lbCounter: document.getElementById('lb-counter'),
      lbZoomBtn: document.getElementById('lb-zoom-btn'),
      lbZoomLabel: document.getElementById('lb-zoom-label'),
      lbCloseBtn: document.getElementById('lb-close-btn'),
      lbPrevBtn: document.getElementById('lb-prev-btn'),
      lbNextBtn: document.getElementById('lb-next-btn'),
      lbFilmstrip: document.getElementById('lb-filmstrip'),

      // Export Modal
      exportModal: document.getElementById('export-modal'),
      btnExportModal: document.getElementById('btn-export-modal'),
      btnCloseExport: document.getElementById('btn-close-export'),
      exportTextarea: document.getElementById('export-textarea'),
      exportSummary: document.getElementById('export-summary'),
      btnDownloadHtml: document.getElementById('btn-download-html'),
      btnCopyManifest: document.getElementById('btn-copy-manifest'),
      btnDownloadManifest: document.getElementById('btn-download-manifest'),
      copyFeedback: document.getElementById('copy-feedback')
    };

    /**
     * ============================================================================
     * 4. ASYMMETRIC EDITORIAL BLUEPRINTS & MINIMAL SEQUENTIAL RENDERING
     * ============================================================================
     */
    function computeAspectRatioLabel(w, h) {
      if (!w || !h) return '';
      const gcd = (a, b) => (b === 0 ? a : gcd(b, a % b));
      const divisor = gcd(w, h);
      const rw = Math.round(w / divisor);
      const rh = Math.round(h / divisor);
      if (rw <= 21 && rh <= 21) return `${rw}:${rh}`;
      return (w / h).toFixed(2) + ':1';
    }

    /**
     * Builds zero-gap editorial row blueprints for each Set while strictly
     * preserving the exact sequence order (A1 -> A2 -> A3...):
     *   - Portrait Sets: Mixes asymmetric 3-up blocks (1 tall hero on left or right
     *     paired with 2 half-height portrait frames stacked vertically on the opposite side)
     *     so both stacked portrait frames keep their true portrait proportions and match
     *     the exact height of the big portrait frame next to them.
     *   - Landscape Sets: Alternates wide 2-up diptychs, full-bleed cinematic heroes,
     *     and 3-up filmstrips so every row aligns flush edge-to-edge with zero dead space.
     *   - Mixed Sets: Uses proportional aspect-ratio justified rows so portrait and
     *     landscape frames share the exact same row height cleanly.
     *   - Explicit Set overrides:
     *       * Set B: Only the very last image is full-size
     *       * Set C: The very last image is full-size
     *       * Set E: The very last image is full-size
     */
    function buildSetRowsForSlice(sliceItems, setMode, options = {}) {
      const n = sliceItems.length;
      const rows = [];
      if (n === 0) return rows;

      let cursor = 0;

      if (setMode === 'portrait') {
        const targetTriplets = options.maxTriplets !== undefined
          ? options.maxTriplets
          : (n >= 12 ? 3 : n >= 7 ? 2 : n >= 4 ? 1 : 0);
        let tripletsPlaced = 0;
        let flipSide = Math.random() > 0.5;

        while (cursor < n) {
          const rem = n - cursor;
          const canPlaceTriplet = rem >= 3 && rem !== 4 && tripletsPlaced < targetTriplets;

          if (canPlaceTriplet && (cursor > 0 || n <= 5 || Math.random() > 0.35)) {
            rows.push({
              type: flipSide ? 'portrait-hero-right' : 'portrait-hero-left',
              ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id, sliceItems[cursor + 2].id]
            });
            cursor += 3;
            tripletsPlaced++;
            flipSide = !flipSide;
          } else if (rem === 4) {
            rows.push({ type: 'portrait-pair', ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id] });
            rows.push({ type: 'portrait-pair', ids: [sliceItems[cursor + 2].id, sliceItems[cursor + 3].id] });
            cursor += 4;
          } else if (rem >= 3) {
            rows.push({
              type: 'portrait-trio',
              ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id, sliceItems[cursor + 2].id]
            });
            cursor += 3;
          } else if (rem === 2) {
            rows.push({ type: 'portrait-pair', ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id] });
            cursor += 2;
          } else {
            rows.push({ type: 'portrait-single', ids: [sliceItems[cursor].id] });
            cursor += 1;
          }
        }
      } else if (setMode === 'landscape') {
        const targetHeroes = options.maxHeroes !== undefined
          ? options.maxHeroes
          : (n >= 12 ? 3 : n >= 7 ? 2 : n >= 3 ? 1 : 0);
        let heroesPlaced = 0;

        while (cursor < n) {
          const rem = n - cursor;
          const shouldPlaceHero =
            heroesPlaced < targetHeroes &&
            rem !== 2 &&
            (cursor === 0 || cursor >= Math.floor(n * 0.45));

          if (shouldPlaceHero) {
            rows.push({ type: 'landscape-hero', ids: [sliceItems[cursor].id] });
            cursor += 1;
            heroesPlaced++;
          } else if (rem === 3 && n >= 6) {
            rows.push({
              type: 'landscape-trio',
              ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id, sliceItems[cursor + 2].id]
            });
            cursor += 3;
          } else if (rem >= 2) {
            rows.push({ type: 'landscape-pair', ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id] });
            cursor += 2;
          } else {
            rows.push({ type: 'landscape-hero', ids: [sliceItems[cursor].id] });
            cursor += 1;
          }
        }
      } else {
        while (cursor < n) {
          const rem = n - cursor;
          if (rem === 1) {
            rows.push({ type: 'justified-row', ids: [sliceItems[cursor].id] });
            cursor += 1;
          } else if (rem === 4) {
            rows.push({ type: 'justified-row', ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id] });
            rows.push({ type: 'justified-row', ids: [sliceItems[cursor + 2].id, sliceItems[cursor + 3].id] });
            cursor += 4;
          } else if (rem >= 3 && (rem % 3 === 0 || rem >= 5)) {
            rows.push({
              type: 'justified-row',
              ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id, sliceItems[cursor + 2].id]
            });
            cursor += 3;
          } else {
            rows.push({ type: 'justified-row', ids: [sliceItems[cursor].id, sliceItems[cursor + 1].id] });
            cursor += 2;
          }
        }
      }

      return rows;
    }

    function buildEditorialBlueprints(items) {
      const blueprints = new Map();
      const setGroups = new Map();

      items.forEach(item => {
        const key = item.category || 'Unsequenced';
        if (!setGroups.has(key)) setGroups.set(key, []);
        setGroups.get(key).push(item);
      });

      setGroups.forEach((groupItems, key) => {
        const n = groupItems.length;
        const setCode = (groupItems[0]?.set || '').toUpperCase();
        const portraitCount = groupItems.filter(i => i.orientation === 'portrait').length;
        const portraitRatio = n > 0 ? portraitCount / n : 0;
        const setMode = portraitRatio >= 0.7 ? 'portrait' : portraitRatio <= 0.3 ? 'landscape' : 'mixed';

        // Set B: ONLY the very last image is full-size (no mid-set heroes/triplets)
        // Set C & Set E: The very last image is full-size
        if ((setCode === 'B' || setCode === 'C' || setCode === 'E') && n > 0) {
          const lastItem = groupItems[n - 1];
          const leadingItems = groupItems.slice(0, n - 1);
          const leadingOptions = setCode === 'B'
            ? { maxTriplets: 0, maxHeroes: 0 }
            : {};

          const rows = buildSetRowsForSlice(leadingItems, setMode, leadingOptions);
          rows.push({ type: 'full-size-finale', ids: [lastItem.id] });
          blueprints.set(key, rows);
          return;
        }

        blueprints.set(key, buildSetRowsForSlice(groupItems, setMode));
      });

      state.setBlueprints = blueprints;
    }

    /**
     * Randomly selects full-size featured frames per Set based on Set size:
     *   - Small set (2–6 images):  1 full-size image
     *   - Medium set (7–11 images): 2 well-spaced full-size images
     *   - Large set (12+ images):  3 well-spaced full-size images
     */
    function assignFeaturedFramesPerSet(items) {
      const featured = new Set();
      const setGroups = new Map();

      items.forEach(item => {
        const key = item.category || 'Unsequenced';
        if (!setGroups.has(key)) setGroups.set(key, []);
        setGroups.get(key).push(item);
      });

      setGroups.forEach(groupItems => {
        const n = groupItems.length;
        if (n < 2) return;

        let targetCount = 1;
        if (n >= 12) targetCount = 3;
        else if (n >= 7) targetCount = 2;

        // Divide the set into `targetCount` segments and pick a random index within each segment
        // so featured full-size frames feel balanced and never cluster awkwardly
        const segSize = n / targetCount;
        for (let s = 0; s < targetCount; s++) {
          const start = Math.floor(s * segSize);
          const end = Math.max(start + 1, Math.floor((s + 1) * segSize));
          const chosenIdx = start + Math.floor(Math.random() * (end - start));
          if (groupItems[chosenIdx]) {
            featured.add(groupItems[chosenIdx].id);
          }
        }
      });

      state.featuredIds = featured;
    }

    function renderCategoryPills() {
      const categories = ['All'];
      for (const item of state.allItems) {
        if (item.category && !categories.includes(item.category)) {
          categories.push(item.category);
        }
      }

      if (!categories.includes(state.activeCategory)) {
        state.activeCategory = 'All';
      }

      els.categoryPills.innerHTML = categories.map(cat => {
        const isActive = cat === state.activeCategory;
        const label = cat === 'All' ? 'All' : cat;

        return `
          <button
            type="button"
            data-category="${escapeHtml(cat)}"
            class="cat-pill shrink-0 px-3 py-1 rounded-xl text-xs font-medium transition cursor-pointer ${
              isActive
                ? 'bg-zinc-100 text-zinc-950'
                : 'text-zinc-400 hover:text-zinc-100 hover:bg-white/5'
            }"
          >
            ${escapeHtml(label)}
          </button>
        `;
      }).join('');

      els.categoryPills.querySelectorAll('.cat-pill').forEach(btn => {
        btn.addEventListener('click', () => {
          const chosen = btn.getAttribute('data-category');
          if (chosen === 'All') {
            state.activeCategory = 'All';
            renderCategoryPills();
            applyFilters();
            window.scrollTo({ top: 0, behavior: 'smooth' });
          } else if (state.activeCategory === 'All') {
            const sectionEl = document.getElementById(`set-section-${chosen.replace(/\s+/g, '-')}`);
            if (sectionEl) {
              const headerOffset = 72;
              const y = sectionEl.getBoundingClientRect().top + window.scrollY - headerOffset;
              window.scrollTo({ top: Math.max(0, y), behavior: 'smooth' });
              highlightActivePill(chosen);
              return;
            }
            state.activeCategory = chosen;
            renderCategoryPills();
            applyFilters();
          } else {
            state.activeCategory = chosen;
            renderCategoryPills();
            applyFilters();
            window.scrollTo({ top: 0, behavior: 'smooth' });
          }
        });
      });
    }

    function highlightActivePill(activeCatName) {
      els.categoryPills.querySelectorAll('.cat-pill').forEach(btn => {
        const cat = btn.getAttribute('data-category');
        const isCurrent = cat === activeCatName && state.activeCategory === 'All';
        btn.classList.toggle('text-zinc-100', isCurrent);
        btn.classList.toggle('bg-white/10', isCurrent);
      });
    }

    function applyFilters() {
      state.filteredItems = state.allItems.filter(item => {
        const matchesCat = state.activeCategory === 'All' || item.category === state.activeCategory;
        const matchesOrient = state.activeOrientation === 'all' || item.orientation === state.activeOrientation;
        return matchesCat && matchesOrient;
      });

      // Recompute balanced blueprints if user filtered down to Portrait-only or Landscape-only
      buildEditorialBlueprints(state.filteredItems);
      renderGalleryView();
    }

    function renderFrameCard(entry, animIdx, extraClasses = '', inlineStyle = '') {
      const { item, filteredIdx } = entry;
      return `
        <article
          class="editorial-frame card-animate group cursor-zoom-in ${extraClasses}"
          style="animation-delay: ${Math.min(animIdx * 18, 220)}ms; ${inlineStyle}"
          data-index="${filteredIdx}"
          data-set-cat="${escapeHtml(item.category)}"
          tabindex="0"
          role="button"
          aria-label="Inspect image"
        >
          <img
            src="${item.src}"
            alt=""
            loading="lazy"
            decoding="async"
          />
        </article>
      `;
    }

    function renderEditorialRow(row, entryById, animOffset) {
      const entries = row.ids.map(id => entryById.get(id)).filter(Boolean);
      if (entries.length === 0) return '';

      // 1. Portrait Asymmetric 3-Up: Big Portrait on Left + Two Half-Height Stacked Portraits on Right
      // Mathematically, 2 stacked portrait cards of the same aspect ratio have half the width of 1 big
      // portrait card, so a 2:1 column split (8 cols + 4 cols, or 2fr : 1fr) makes the height of the
      // two stacked portrait photos match the exact height of the larger portrait photo beside them.
      if (row.type === 'portrait-hero-left' && entries.length === 3) {
        const heroRatio = (entries[0].item.width && entries[0].item.height)
          ? `${entries[0].item.width} / ${entries[0].item.height}`
          : '3 / 4';
        const subRatio1 = (entries[1].item.width && entries[1].item.height)
          ? `${entries[1].item.width} / ${entries[1].item.height}`
          : '3 / 4';
        const subRatio2 = (entries[2].item.width && entries[2].item.height)
          ? `${entries[2].item.width} / ${entries[2].item.height}`
          : '3 / 4';

        return `
          <div class="grid grid-cols-1 sm:grid-cols-12 gap-3 sm:gap-4 items-stretch">
            <div class="sm:col-span-8">
              ${renderFrameCard(entries[0], animOffset, 'h-full', `aspect-ratio: ${heroRatio};`)}
            </div>
            <div class="sm:col-span-4 grid grid-cols-2 sm:grid-cols-1 sm:grid-rows-2 gap-3 sm:gap-4">
              ${renderFrameCard(entries[1], animOffset + 1, 'h-full', `aspect-ratio: ${subRatio1};`)}
              ${renderFrameCard(entries[2], animOffset + 2, 'h-full', `aspect-ratio: ${subRatio2};`)}
            </div>
          </div>
        `;
      }

      // 2. Portrait Asymmetric 3-Up: Two Half-Height Stacked Portraits on Left + Big Portrait on Right
      if (row.type === 'portrait-hero-right' && entries.length === 3) {
        const subRatio1 = (entries[0].item.width && entries[0].item.height)
          ? `${entries[0].item.width} / ${entries[0].item.height}`
          : '3 / 4';
        const subRatio2 = (entries[1].item.width && entries[1].item.height)
          ? `${entries[1].item.width} / ${entries[1].item.height}`
          : '3 / 4';
        const heroRatio = (entries[2].item.width && entries[2].item.height)
          ? `${entries[2].item.width} / ${entries[2].item.height}`
          : '3 / 4';

        return `
          <div class="grid grid-cols-1 sm:grid-cols-12 gap-3 sm:gap-4 items-stretch">
            <div class="sm:col-span-4 grid grid-cols-2 sm:grid-cols-1 sm:grid-rows-2 gap-3 sm:gap-4 order-2 sm:order-1">
              ${renderFrameCard(entries[0], animOffset, 'h-full', `aspect-ratio: ${subRatio1};`)}
              ${renderFrameCard(entries[1], animOffset + 1, 'h-full', `aspect-ratio: ${subRatio2};`)}
            </div>
            <div class="sm:col-span-8 order-1 sm:order-2">
              ${renderFrameCard(entries[2], animOffset + 2, 'h-full', `aspect-ratio: ${heroRatio};`)}
            </div>
          </div>
        `;
      }

      // 3. Portrait 3-Across Balanced Row
      if (row.type === 'portrait-trio') {
        return `
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 sm:gap-4">
            ${entries.map((e, i) => renderFrameCard(e, animOffset + i, 'aspect-[3/4]')).join('')}
          </div>
        `;
      }

      // 4. Portrait 2-Across Diptych
      if (row.type === 'portrait-pair') {
        return `
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 sm:gap-4">
            ${entries.map((e, i) => renderFrameCard(e, animOffset + i, 'aspect-[3/4]')).join('')}
          </div>
        `;
      }

      // 5. Portrait Single Centered Hero
      if (row.type === 'portrait-single') {
        return `
          <div class="max-w-xl mx-auto w-full">
            ${renderFrameCard(entries[0], animOffset, 'aspect-[3/4]')}
          </div>
        `;
      }

      // 6. Full-Size Finale (Full width of the gallery container, preserving true aspect ratio)
      if (row.type === 'full-size-finale') {
        const ratio = entries[0].item.width && entries[0].item.height
          ? `${entries[0].item.width} / ${entries[0].item.height}`
          : '3 / 4';
        return `
          <div class="w-full">
            ${renderFrameCard(entries[0], animOffset, 'w-full', `aspect-ratio: ${ratio};`)}
          </div>
        `;
      }

      // 7. Landscape Full-Width Panoramic Hero
      if (row.type === 'landscape-hero') {
        const ratio = entries[0].item.width && entries[0].item.height
          ? `${entries[0].item.width} / ${entries[0].item.height}`
          : '16 / 9';
        return `
          <div class="w-full">
            ${renderFrameCard(entries[0], animOffset, 'max-h-[82vh]', `aspect-ratio: ${ratio};`)}
          </div>
        `;
      }

      // 7. Landscape 2-Up Edge-to-Edge Diptych
      if (row.type === 'landscape-pair') {
        return `
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 sm:gap-4">
            ${entries.map((e, i) => renderFrameCard(e, animOffset + i, 'aspect-[3/2]')).join('')}
          </div>
        `;
      }

      // 8. Landscape 3-Up Filmstrip Row
      if (row.type === 'landscape-trio') {
        return `
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 sm:gap-4">
            ${entries.map((e, i) => renderFrameCard(e, animOffset + i, 'aspect-[3/2]')).join('')}
          </div>
        `;
      }

      // 9. Mixed Orientation Justified Row (equal height across portrait & landscape in the same row)
      if (entries.length === 1) {
        const ratio = entries[0].item.width && entries[0].item.height
          ? `${entries[0].item.width} / ${entries[0].item.height}`
          : '4 / 3';
        return `
          <div class="max-w-3xl mx-auto w-full">
            ${renderFrameCard(entries[0], animOffset, 'max-h-[80vh]', `aspect-ratio: ${ratio};`)}
          </div>
        `;
      }

      return `
        <div class="flex flex-col sm:flex-row gap-3 sm:gap-4">
          ${entries.map((e, i) => {
            const ar = (e.item.width && e.item.height) ? (e.item.width / e.item.height) : 1;
            return renderFrameCard(
              e,
              animOffset + i,
              'w-full sm:w-auto',
              `flex: ${ar.toFixed(4)} 1 0%; aspect-ratio: ${e.item.width || 4} / ${e.item.height || 3};`
            );
          }).join('')}
        </div>
      `;
    }

    function renderGalleryView() {
      const items = state.filteredItems;
      const total = items.length;

      if (total === 0) {
        els.galleryContainer.innerHTML = '';
        els.emptyState.classList.remove('hidden');
        return;
      }

      els.emptyState.classList.add('hidden');

      // Group filtered items strictly in Set order (A -> B -> C -> D...)
      const groups = [];
      const groupMap = new Map();
      const entryById = new Map();

      items.forEach((item, filteredIdx) => {
        const key = item.category || 'Unsequenced';
        if (!groupMap.has(key)) {
          const grp = { category: key, set: item.set, entries: [] };
          groupMap.set(key, grp);
          groups.push(grp);
        }
        const entry = { item, filteredIdx };
        groupMap.get(key).entries.push(entry);
        entryById.set(item.id, entry);
      });

      els.galleryContainer.innerHTML = `
        <div class="max-w-6xl mx-auto">
          ${groups.map((grp, groupIdx) => {
            const sectionId = `set-section-${grp.category.replace(/\s+/g, '-')}`;
            const rows = state.setBlueprints.get(grp.category) || [];
            let animCounter = 0;

            return `
              <section id="${escapeHtml(sectionId)}" data-set-section="${escapeHtml(grp.category)}" class="${groupIdx > 0 ? 'mt-20 pt-20 border-t border-white/[0.08]' : ''}">
                <div class="set-editorial-flow">
                  ${rows.map(row => {
                    const html = renderEditorialRow(row, entryById, animCounter);
                    animCounter += row.ids.length;
                    return html;
                  }).join('')}
                </div>
              </section>
            `;
          }).join('')}
        </div>
      `;

      // Attach click & keyboard handlers to every frame
      els.galleryContainer.querySelectorAll('.editorial-frame').forEach(card => {
        const openHandler = () => {
          const index = parseInt(card.getAttribute('data-index'), 10);
          openLightbox(index);
        };
        card.addEventListener('click', openHandler);
        card.addEventListener('keydown', (e) => {
          if (e.key === 'Enter' || e.key === ' ') {
            e.preventDefault();
            openHandler();
          }
        });
      });
    }

    // Track active Set pill silently as user scrolls
    let scrollSpyTicking = false;
    function updateScrollSpyOnScroll() {
      if (scrollSpyTicking) return;
      scrollSpyTicking = true;
      window.requestAnimationFrame(() => {
        scrollSpyTicking = false;
        const frames = els.galleryContainer.querySelectorAll('.editorial-frame');
        if (!frames.length) return;

        const targetY = window.innerHeight * 0.38;
        let closestFrame = frames[0];
        let minDistance = Infinity;

        frames.forEach(frame => {
          const rect = frame.getBoundingClientRect();
          const frameCenter = rect.top + rect.height / 2;
          const dist = Math.abs(frameCenter - targetY);
          if (dist < minDistance) {
            minDistance = dist;
            closestFrame = frame;
          }
        });

        if (closestFrame) {
          const setCat = closestFrame.getAttribute('data-set-cat');
          if (setCat) highlightActivePill(setCat);
        }
      });
    }
    window.addEventListener('scroll', updateScrollSpyOnScroll, { passive: true });

    /**
     * ============================================================================
     * 5. FULLSCREEN LIGHTBOX VIEWER (SWIPE, PINCH/DOUBLE-TAP ZOOM, KEYBOARD)
     * ============================================================================
     */
    function applyImageTransform() {
      els.lbImg.style.transform = `translate3d(${state.panX}px, ${state.panY}px, 0) scale(${state.scale})`;
    }

    function resetZoom() {
      state.isZoomed = false;
      state.scale = 1;
      state.panX = 0;
      state.panY = 0;
      els.lbImg.style.cursor = 'zoom-in';
      els.lbZoomLabel.textContent = 'Zoom';
      applyImageTransform();
    }

    function toggleZoom(targetScale = 2.2) {
      if (state.isZoomed || state.scale > 1.05) {
        resetZoom();
      } else {
        state.isZoomed = true;
        state.scale = targetScale;
        state.panX = 0;
        state.panY = 0;
        els.lbImg.style.cursor = 'grab';
        els.lbZoomLabel.textContent = `${Math.round(targetScale * 100)}%`;
        applyImageTransform();
      }
    }

    function renderLightboxFilmstrip(activeIndex) {
      if (!els.lbFilmstrip) return;
      els.lbFilmstrip.innerHTML = state.filteredItems.map((item, idx) => {
        const isCurrent = idx === activeIndex;
        return `
          <button
            type="button"
            data-film-idx="${idx}"
            class="film-thumb shrink-0 p-0.5 rounded-lg border transition cursor-pointer ${
              isCurrent
                ? 'border-white scale-105 opacity-100'
                : 'border-transparent opacity-45 hover:opacity-85'
            }"
            aria-label="Frame ${idx + 1}"
          >
            <img src="${item.src}" alt="" class="w-8 h-8 object-cover rounded-md bg-zinc-900" />
          </button>
        `;
      }).join('');

      els.lbFilmstrip.querySelectorAll('.film-thumb').forEach(btn => {
        btn.addEventListener('click', (e) => {
          e.stopPropagation();
          const targetIdx = parseInt(btn.getAttribute('data-film-idx'), 10);
          openLightbox(targetIdx);
        });
      });

      const activeThumb = els.lbFilmstrip.querySelector(`[data-film-idx="${activeIndex}"]`);
      if (activeThumb) {
        activeThumb.scrollIntoView({ behavior: 'smooth', block: 'nearest', inline: 'center' });
      }
    }

    function openLightbox(index) {
      if (index < 0 || index >= state.filteredItems.length) return;
      state.lightboxIndex = index;
      resetZoom();

      const item = state.filteredItems[index];

      els.lbImg.src = item.src;
      els.lbImg.alt = '';
      els.lbCounter.textContent = `${index + 1} / ${state.filteredItems.length}`;

      renderLightboxFilmstrip(index);

      els.lightbox.classList.remove('hidden');
      document.body.style.overflow = 'hidden';
    }

    function closeLightbox() {
      els.lightbox.classList.add('hidden');
      document.body.style.overflow = '';
      state.lightboxIndex = -1;
      resetZoom();
    }

    function stepLightbox(delta) {
      if (state.filteredItems.length === 0) return;
      const total = state.filteredItems.length;
      const nextIndex = (state.lightboxIndex + delta + total) % total;
      openLightbox(nextIndex);
    }

    // Touch swipe, pinch-to-zoom, double-tap & desktop pan setup
    (function setupLightboxGestures() {
      let touchStartX = 0;
      let touchStartY = 0;
      let startPanX = 0;
      let startPanY = 0;
      let isDragging = false;
      let initialPinchDist = 0;
      let initialPinchScale = 1;
      let lastTapTime = 0;

      const getDistance = (t1, t2) => Math.hypot(t2.clientX - t1.clientX, t2.clientY - t1.clientY);

      els.lbStage.addEventListener('touchstart', (e) => {
        if (e.touches.length === 2) {
          initialPinchDist = getDistance(e.touches[0], e.touches[1]);
          initialPinchScale = state.scale;
          els.lbImg.classList.add('is-dragging');
        } else if (e.touches.length === 1) {
          const now = Date.now();
          if (now - lastTapTime < 280) {
            // Double-tap zoom toggle on mobile
            e.preventDefault();
            toggleZoom(2.3);
            lastTapTime = 0;
            return;
          }
          lastTapTime = now;

          touchStartX = e.touches[0].clientX;
          touchStartY = e.touches[0].clientY;
          startPanX = state.panX;
          startPanY = state.panY;
          isDragging = true;
          els.lbImg.classList.add('is-dragging');
        }
      }, { passive: false });

      // Touch Move (Pinch zoom, Pan when zoomed, or Horizontal Swipe preview)
      els.lbStage.addEventListener('touchmove', (e) => {
        if (e.touches.length === 2 && initialPinchDist > 0) {
          e.preventDefault();
          const dist = getDistance(e.touches[0], e.touches[1]);
          const nextScale = Math.min(Math.max(1, initialPinchScale * (dist / initialPinchDist)), 4);
          state.scale = nextScale;
          state.isZoomed = nextScale > 1.05;
          if (!state.isZoomed) {
            state.panX = 0;
            state.panY = 0;
          }
          els.lbZoomLabel.textContent = state.isZoomed ? `${Math.round(state.scale * 100)}%` : 'Zoom';
          applyImageTransform();
        } else if (e.touches.length === 1 && isDragging) {
          const dx = e.touches[0].clientX - touchStartX;
          const dy = e.touches[0].clientY - touchStartY;

          if (state.scale > 1.05) {
            e.preventDefault();
            state.panX = startPanX + dx;
            state.panY = startPanY + dy;
            applyImageTransform();
          } else if (Math.abs(dx) > Math.abs(dy)) {
            // Subtle horizontal drag feedback during swipe
            e.preventDefault();
            els.lbImg.style.transform = `translate3d(${dx * 0.35}px, 0, 0) scale(1)`;
          }
        }
      }, { passive: false });

      // Touch End
      els.lbStage.addEventListener('touchend', (e) => {
        els.lbImg.classList.remove('is-dragging');
        initialPinchDist = 0;

        if (!isDragging) return;
        isDragging = false;

        if (state.scale <= 1.05 && e.changedTouches.length === 1) {
          const dx = e.changedTouches[0].clientX - touchStartX;
          const dy = e.changedTouches[0].clientY - touchStartY;

          if (Math.abs(dx) > 52 && Math.abs(dx) > Math.abs(dy) * 1.2) {
            if (dx < 0) stepLightbox(1);
            else stepLightbox(-1);
          } else {
            applyImageTransform();
          }
        }
      });

      // Desktop Mouse Click & Drag Panning when Zoomed
      els.lbImg.addEventListener('mousedown', (e) => {
        if (state.scale <= 1.05) return;
        e.preventDefault();
        isDragging = true;
        touchStartX = e.clientX;
        touchStartY = e.clientY;
        startPanX = state.panX;
        startPanY = state.panY;
        els.lbImg.style.cursor = 'grabbing';
        els.lbImg.classList.add('is-dragging');
      });

      window.addEventListener('mousemove', (e) => {
        if (!isDragging || state.scale <= 1.05) return;
        state.panX = startPanX + (e.clientX - touchStartX);
        state.panY = startPanY + (e.clientY - touchStartY);
        applyImageTransform();
      });

      window.addEventListener('mouseup', () => {
        if (!isDragging) return;
        isDragging = false;
        els.lbImg.classList.remove('is-dragging');
        if (state.scale > 1.05) {
          els.lbImg.style.cursor = 'grab';
        }
      });

      // Desktop Double-Click on Image to Toggle Zoom
      els.lbImg.addEventListener('dblclick', (e) => {
        e.stopPropagation();
        toggleZoom(2.2);
      });

      // Click Backdrop to Close
      els.lbStage.addEventListener('click', (e) => {
        if (e.target === els.lbStage) {
          closeLightbox();
        }
      });
    })();

    /**
     * ============================================================================
     * 6. LOCAL FOLDER / FILES LOADER (PARSES SET LETTER + SEQUENCE NUMBER)
     * ============================================================================
     */
    function inspectImageDimensions(objectUrl) {
      return new Promise((resolve) => {
        const img = new Image();
        img.onload = () => {
          resolve({
            width: img.naturalWidth || 1200,
            height: img.naturalHeight || 900
          });
        };
        img.onerror = () => {
          resolve({ width: 1200, height: 900 });
        };
        img.src = objectUrl;
      });
    }

    async function handleLocalFiles(fileList) {
      const files = Array.from(fileList).filter(f => f.type.startsWith('image/'));
      if (files.length === 0) return;

      // Revoke previous object URLs if user reloaded
      if (state.isUserLoaded) {
        state.allItems.forEach(item => {
          if (item.src.startsWith('blob:')) URL.revokeObjectURL(item.src);
        });
      }

      const loadedItems = await Promise.all(files.map(async (file, idx) => {
        const objectUrl = URL.createObjectURL(file);
        const { width, height } = await inspectImageDimensions(objectUrl);
        const orientation = height > width ? 'portrait' : 'landscape';
        const ratioLabel = computeAspectRatioLabel(width, height);
        const parsed = parseSetAndSequence(file.name);

        return {
          id: `local-${idx + 1}`,
          fileName: file.name,
          hasSequence: parsed.hasSequence,
          set: parsed.set,
          seq: parsed.seq,
          badge: parsed.badge,
          category: parsed.category,
          title: parsed.title,
          orientation,
          width,
          height,
          ratioLabel,
          description: '',
          src: objectUrl
        };
      }));

      // Sort naturally: Set A (1, 2, ... 10) -> Set B (1, 2, ...) -> etc.
      loadedItems.sort(compareGalleryItems);

      state.allItems = loadedItems;
      buildEditorialBlueprints(state.allItems);
      state.isUserLoaded = true;
      state.activeCategory = 'All';
      state.activeOrientation = 'all';
      updateOrientationButtons();

      els.btnResetDemo.classList.remove('hidden');

      renderCategoryPills();
      applyFilters();
    }

    /**
     * ============================================================================
     * 7. EXPORT MANIFEST & STANDALONE HTML PACKAGE
     * ============================================================================
     */
    function buildManifestArray() {
      return state.allItems.map((item, idx) => ({
        id: `item-${idx + 1}`,
        fileName: item.fileName || `image-${idx + 1}.jpg`,
        set: item.set,
        seq: item.seq,
        badge: item.badge,
        title: item.title,
        category: item.category,
        orientation: item.orientation,
        width: item.width,
        height: item.height,
        ratioLabel: item.ratioLabel,
        description: item.description,
        src: `./images/${item.fileName || `image-${idx + 1}.jpg`}`
      }));
    }

    function buildManifestJson() {
      return JSON.stringify(buildManifestArray(), null, 2);
    }

    function openExportModal() {
      const jsonStr = buildManifestJson();
      els.exportTextarea.value = jsonStr;
      els.exportSummary.textContent = `${state.allItems.length} ordered items · Ready for hosting`;
      els.copyFeedback.textContent = '';
      els.exportModal.classList.remove('hidden');
    }

    function downloadStandaloneHtml() {
      const manifestJson = buildManifestJson();
      const rawHtml = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
      const populatedHtml = rawHtml.replace(
        'const EMBEDDED_GALLERY_ITEMS = null;',
        `const EMBEDDED_GALLERY_ITEMS = ${manifestJson};`
      );
      const blob = new Blob([populatedHtml], { type: 'text/html;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'index.html';
      a.click();
      URL.revokeObjectURL(url);
      els.copyFeedback.textContent = 'Downloaded index.html — place it next to your images/ folder to host anywhere.';
    }

    /**
     * ============================================================================
     * 8. EVENT LISTENERS & INITIALIZATION
     * ============================================================================
     */
    function updateOrientationButtons() {
      els.orientBtns.forEach(btn => {
        const val = btn.getAttribute('data-orientation');
        if (val === state.activeOrientation) {
          btn.classList.add('bg-zinc-700/80', 'text-white');
          btn.classList.remove('text-zinc-400');
        } else {
          btn.classList.remove('bg-zinc-700/80', 'text-white');
          btn.classList.add('text-zinc-400');
        }
      });
    }

    function escapeHtml(str) {
      return String(str)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;')
        .replace(/"/g, '&quot;')
        .replace(/'/g, '&#039;');
    }

    // Orientation filter clicks
    els.orientBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        state.activeOrientation = btn.getAttribute('data-orientation');
        updateOrientationButtons();
        applyFilters();
      });
    });

    els.btnResetFilters.addEventListener('click', () => {
      state.activeCategory = 'All';
      state.activeOrientation = 'all';
      updateOrientationButtons();
      renderCategoryPills();
      applyFilters();
    });

    // File & Folder buttons
    els.btnLoadFiles.addEventListener('click', () => els.fileInputMulti.click());
    els.btnLoadFolder.addEventListener('click', () => els.fileInputFolder.click());
    els.fileInputMulti.addEventListener('change', (e) => handleLocalFiles(e.target.files));
    els.fileInputFolder.addEventListener('change', (e) => handleLocalFiles(e.target.files));

    // Reset back to 50-item demo
    els.btnResetDemo.addEventListener('click', () => {
      if (state.isUserLoaded) {
        state.allItems.forEach(item => {
          if (item.src.startsWith('blob:')) URL.revokeObjectURL(item.src);
        });
      }
      initDemoGallery();
    });

    // Drag & Drop anywhere on window
    let dragCounter = 0;
    window.addEventListener('dragenter', (e) => {
      if (e.dataTransfer && Array.from(e.dataTransfer.types).includes('Files')) {
        dragCounter++;
        els.dropOverlay.classList.remove('hidden');
      }
    });
    window.addEventListener('dragleave', () => {
      dragCounter = Math.max(0, dragCounter - 1);
      if (dragCounter === 0) {
        els.dropOverlay.classList.add('hidden');
      }
    });
    window.addEventListener('dragover', (e) => e.preventDefault());
    window.addEventListener('drop', (e) => {
      e.preventDefault();
      dragCounter = 0;
      els.dropOverlay.classList.add('hidden');
      if (e.dataTransfer && e.dataTransfer.files.length > 0) {
        handleLocalFiles(e.dataTransfer.files);
      }
    });

    // Lightbox controls
    els.lbCloseBtn.addEventListener('click', closeLightbox);
    els.lbPrevBtn.addEventListener('click', () => stepLightbox(-1));
    els.lbNextBtn.addEventListener('click', () => stepLightbox(1));
    els.lbZoomBtn.addEventListener('click', () => toggleZoom(2.2));

    // Keyboard shortcuts
    window.addEventListener('keydown', (e) => {
      if (!els.exportModal.classList.contains('hidden')) {
        if (e.key === 'Escape') els.exportModal.classList.add('hidden');
        return;
      }

      if (els.lightbox.classList.contains('hidden')) return;

      if (e.key === 'Escape') closeLightbox();
      else if (e.key === 'ArrowRight') stepLightbox(1);
      else if (e.key === 'ArrowLeft') stepLightbox(-1);
      else if (e.key.toLowerCase() === 'z') toggleZoom(2.2);
    });

    // Export Modal controls
    els.btnExportModal.addEventListener('click', openExportModal);
    els.btnCloseExport.addEventListener('click', () => els.exportModal.classList.add('hidden'));
    els.exportModal.addEventListener('click', (e) => {
      if (e.target === els.exportModal) els.exportModal.classList.add('hidden');
    });
    els.btnDownloadHtml.addEventListener('click', downloadStandaloneHtml);

    els.btnCopyManifest.addEventListener('click', () => {
      els.exportTextarea.select();
      try {
        document.execCommand('copy');
        els.copyFeedback.textContent = 'Copied JSON manifest to clipboard.';
      } catch (err) {
        els.copyFeedback.textContent = 'Select the text above and press Ctrl/Cmd + C.';
      }
    });

    els.btnDownloadManifest.addEventListener('click', () => {
      const blob = new Blob([els.exportTextarea.value], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = 'gallery-manifest.json';
      a.click();
      URL.revokeObjectURL(url);
    });

    // Boot Demo Gallery
    function initDemoGallery() {
      state.allItems = buildDemoCollection();
      buildEditorialBlueprints(state.allItems);
      state.isUserLoaded = false;
      state.activeCategory = 'All';
      state.activeOrientation = 'all';
      els.btnResetDemo.classList.add('hidden');
      updateOrientationButtons();
      renderCategoryPills();
      applyFilters();
    }

    window.addEventListener('DOMContentLoaded', initDemoGallery);
  </script>

</body></html>
