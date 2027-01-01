---
title: "Configuration वर्ग"
second_title: "Aspose.HTML for Java API संदर्भ"
description: "com.aspose.html.Configuration वर्ग। वह कॉन्फ़िगरेशन संदर्भ वस्तु को दर्शाता है जिसका उपयोग एप्लिकेशन के पर्यावरण सेटिंग्स को स्थापित करने के लिए किया जाता है। कॉन्फ़िगरेशन प्रबंधन के दौरान आप कस्टम उपयोगकर्ता स्टाइलशीट लागू करके दस्तावेज़ शैली को ओवरराइड कर सकते हैं या एप्लिकेशन से किसी भी वेब अनुरोध को संभाल सकते हैं तथा स्क्रिप्ट नीति को कॉन्फ़िगर कर सकते हैं। विवरण पर्यावरण कॉन्फ़िगरेशन गाइड में हैं।"
type: docs

url: /hi/java/com.aspose.html/configuration/
---
## Configuration class

यह कॉन्फ़िगरेशन कॉन्टेक्स्ट ऑब्जेक्ट को दर्शाता है जिसका उपयोग एप्लिकेशन के लिए पर्यावरण सेटिंग्स को सेट करने में किया जाता है। कॉन्फ़िगरेशन प्रबंधन के दौरान आप कस्टम यूज़र स्टाइलशीट लागू करके दस्तावेज़ शैली को ओवरराइड कर सकते हैं, या एप्लिकेशन से किसी भी वेब अनुरोध को संभाल सकते हैं तथा स्क्रिप्ट नीति को कॉन्फ़िगर कर सकते हैं। विवरण [Environment Configuration guide](https://docs.aspose.com/html/net/working-with-documents/environment-configuration/) में उपलब्ध है।

```java
public class Configuration : IDisposable, IServiceProvider
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [Configuration](configuration/)() | `class` का एक नया उदाहरण आरंभ करता है। |

## प्रॉपर्टीज़

| नाम | विवरण |
| --- | --- |
[getSecurity]
[setSecurity] Gets or sets the sandboxing flag of the configuration. Refer to article about [sandboxing](https://docs.aspose.com/html/net/working-with-documents/environment-configuration/#sandboxing). |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| static [Create](../../com.aspose.html/configuration/create/#create)() | Configuration वस्तु का उदाहरण बनाएँ और कॉन्फ़िगर करें। |
| static [Create](../../com.aspose.html/configuration/create/#create_1)(Action&lt;IConfigurationBuilder&gt;) | Configuration वस्तु का उदाहरण बनाएँ और कॉन्फ़िगर करें। |
| [dispose](../../com.aspose.html/configuration/dispose/)() | ऐप्लिकेशन-परिभाषित कार्यों को निष्पादित करता है जो अनमैनेज्ड संसाधनों को मुक्त करने, रिलीज़ करने या रीसेट करने से संबंधित हैं। |
| [getService](../../com.aspose.html/configuration/getservice/#getservice)(Type) | अनुरोधित सेवा प्राप्त करता है। |
| [GetService&lt;T&gt;](../../com.aspose.html/configuration/getservice/#getservice_1)() | अनुरोधित सेवा प्राप्त करता है। |

## टिप्पणियाँ

आप पूर्ण उदाहरण और डेटा फ़ाइलें [GitHub](https://github.com/aspose-html/Aspose.HTML-Documentation) से डाउनलोड कर सकते हैं।

## उदाहरण

```java
import System;
import System.Diagnostics;
import System.IO;
import Aspose.Html;
import com.aspose.html.net;
import com.aspose.html.services;

    // यह संदेश हैंडलर अनुरोध की प्रक्रिया की शुरुआत और समाप्ति के बारे में एक संदेश प्रिंट करता है।
    public class LogMessageHandler : MessageHandler
    {
      // Invoke() मेथड को ओवरराइड करें।
      public void Invoke(INetworkOperationContext context)
      {
        Debug.WriteLine("Start processing request: " + context.Request.RequestUri);

        // श्रृंखला में अगले संदेश हैंडलर को Invoke करें।
        Next(context);

        Debug.WriteLine("Finish processing request: " + context.Request.RequestUri);
      }
    }
```

```java
    public void CreateACustomMessageHandlerTest()
    {
      // Configuration क्लास का एक इंस्टेंस बनाएं।
      using var configuration = new Configuration();

      // LogMessageHandler को मौजूदा संदेश हैंडलरों की श्रृंखला में जोड़ें।
      var service = configuration.GetService<INetworkService>();
      var handlers = service.MessageHandlers;
           
      handlers.Insert(0, new LogMessageHandler());

      // स्रोत दस्तावेज़ फ़ाइल का पथ तैयार करें।
      String documentPath = Path.Combine(DataDir, "input.htm");

      // निर्दिष्ट कॉन्फ़िगरेशन के साथ एक HTML दस्तावेज़ को इनिशियलाइज़ करें।
      using var document = new HTMLDocument(documentPath, configuration);
    }
```

```java
import Aspose.Html;
import com.aspose.html.converters;
import com.aspose.html.net;
import com.aspose.html.saving;
import com.aspose.html.services;
import System;
import System.Collections.Generic;
import System.IO;
import System.Net;
import System.Text;

public void SandboxingSample()
    {
      // HTML कोड तैयार करें और उसे फ़ाइल में सहेजें
      var code = "<span>Hello World!!</span> " +
            "<script>document.write('Have a nice day!');</script>";

      File.WriteAllText(Path.Combine(OutputDir, "sandboxing.html"), code);

      // Configuration का एक इंस्टेंस बनाएं।
      using (var configuration = new Configuration())
      {
        // 'scripts' को अविश्वसनीय संसाधन के रूप में चिह्नित करें।
        configuration.Security |= Sandbox.Scripts;

        // निर्दिष्ट कॉन्फ़िगरेशन के साथ एक HTML दस्तावेज़ को इनिशियलाइज़ करें।
        using (var document = new HTMLDocument(Path.Combine(OutputDir, "sandboxing.html"), configuration))
        {
          // HTML को PDF में बदलें
          Converter.ConvertHTML(document, new PdfSaveOptions(), Path.Combine(OutputDir, "sandboxing_out.pdf"));
        }
      }       
    }
```

*OutputDir - user output folder path.

### संबंधित देखें

* package [com.aspose.html](../../com.aspose.html/)
* package [Aspose.HTML](../../)
