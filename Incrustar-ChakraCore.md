ChakraCore se puede incrustar a través de JavaScript Runtime (JSRT) API. Este documento describe los aspectos básicos de la incrustación con una muestra Hello-world para que comiences. Para obtener más información sobre JSRT, visite Descripción general de JavaScript Runtime (JSRT) .

Windows
Antes de que empieces
Primero debes clonar y construir ChakraCore. Hay algunos archivos que necesitará

ChakraCore.h , ChakraCommon.h , ChakraCommonWindows.h y ChakraDebug.h from lib\jsrt\, que son los encabezados.
ChakraCore.lib y ChakraCore.dll de Build\VcBuild\bin\[platform+output]\.
Los usuarios de C # solo necesitan ChakraCore.dll .

Use JSRT con Visual Studio
Para usar JSRT en un proyecto de C ++ :

Copia los encabezados en tu proyecto
#include "ChakraCore.h" en tu proyecto
En Visual Studio, vaya a <your project> > Properties > Configuration Properties > Linker > Input > Additional Dependenciesy agregue una referencia a ChakraCore.lib .
Copie ChakraCore.dll en el directorio de salida del proyecto.
Para usar JSRT en un proyecto de C # :

Copie ChakraCore.dll en el directorio de salida del proyecto.
En general, use PInvoke para llamar a las API de JSRT. Puede copiar un contenedor de nuestra muestra . A veces, puede haber nuevas API que aún no hemos agregado al contenedor, pero puede importar desde ChakraCore.dll de esta manera,
[DllImport("ChakraCore.dll")] 
internal static extern JavaScriptErrorCode JsCreateRuntime(JavaScriptRuntimeAttributes attributes, JavaScriptThreadServiceCallback threadService, out JavaScriptRuntime runtime); 
Alternativamente, también puede intentar usar un contenedor .NET de nivel superior .

Hola Mundo!
Una muestra para ayudarlo a comprender cómo integrar ChakraCore con las API de JSRT. Para usuarios de C #, consulte la siguiente sección .

#include "ChakraCore.h"
#include <string>
#include <iostream>

using namespace std;

int main()
{
    JsRuntimeHandle runtime;
    JsContextRef context;
    JsValueRef result;
    unsigned currentSourceContext = 0;

    // Your script; try replace hello-world with something else
    wstring script = L"(()=>{return \'Hello world!\';})()";

    // Create a runtime. 
    JsCreateRuntime(JsRuntimeAttributeNone, nullptr, &runtime);

    // Create an execution context. 
    JsCreateContext(runtime, &context);

    // Now set the current execution context.
    JsSetCurrentContext(context);

    // Run the script.
    JsRunScript(script.c_str(), currentSourceContext++, L"", &result);

    // Convert your script result to String in JavaScript; redundant if your script returns a String
    JsValueRef resultJSString;
    JsConvertValueToString(result, &resultJSString);

    // Project script result back to C++.
    const wchar_t *resultWC;
    size_t stringLength;
    JsStringToPointer(resultJSString, &resultWC, &stringLength);

    wstring resultW(resultWC);
    cout << string(resultW.begin(), resultW.end()) << endl;
    system("pause");

    // Dispose runtime
    JsSetCurrentContext(JS_INVALID_REFERENCE);
    JsDisposeRuntime(runtime);
    
    return 0;
}
Para construir y ejecutar esta muestra,

Cree un nuevo proyecto de C ++ en Visual Studio y agregue el código anterior a un archivo .cpp. Alternativamente, descargue esta muestra aquí .
Complete el Antes de comenzar y Use JSRT con los pasos de Visual Studio .
En Visual Studio, construya la muestra presionando F6o utilizando Build > Build Solution. Asegúrese de que la compilación tenga como objetivo la misma plataforma que ChakraCore.dll que creó anteriormente.
Ejecute la muestra presionando Ctrl+F5o usando Debug > Start Without Debugging.
Hola Mundo! (DO#)
Versión C # de la muestra Hello-world anterior. Tenga en cuenta que las API de JSRT son API de C ++, esta muestra supone un contenedor de C # .

using System;
using System.Runtime.InteropServices;
// wrapper namespace
using ChakraHost.Hosting;

public class HelloWorld
{
    static void Main() {
        JavaScriptRuntime runtime;
        JavaScriptContext context;
        JavaScriptSourceContext currentSourceContext = JavaScriptSourceContext.FromIntPtr(IntPtr.Zero);
        JavaScriptValue result;

        // Your script, try replace the basic hello world with something else
        string script = "(()=>{return \'Hello world!\';})()";

        // Create a runtime. 
        Native.JsCreateRuntime(JavaScriptRuntimeAttributes.None, null, out runtime);
        
        // Create an execution context. 
        Native.JsCreateContext(runtime, out context);
        
        // Now set the execution context as being the current one on this thread.
        Native.JsSetCurrentContext(context);
        
        // Run the script.
        Native.JsRunScript(script, currentSourceContext++, "", out result);

        // Convert your script result to String in JavaScript; redundant if your script returns a String
        JavaScriptValue resultJSString;
        Native.JsConvertValueToString(result, out resultJSString);
        
        // Project script result in JS back to C#.
        IntPtr resultPtr;
        UIntPtr stringLength;
        Native.JsStringToPointer(resultJSString, out resultPtr, out stringLength);

        string resultString = Marshal.PtrToStringUni(resultPtr);
        Console.WriteLine(resultString);
        Console.ReadLine();

        // Dispose runtime
        Native.JsSetCurrentContext(JavaScriptContext.Invalid);
        Native.JsDisposeRuntime(runtime);
    }
}