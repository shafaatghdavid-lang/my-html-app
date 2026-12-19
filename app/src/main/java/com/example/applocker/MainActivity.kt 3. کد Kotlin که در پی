
package com.example.applocker

import android.app.Activity
import android.content.Context
import android.content.Intent
import android.content.pm.PackageManager
import android.os.Bundle
import android.webkit.JavascriptInterface
import android.webkit.WebView
import android.webkit.WebViewClient
import org.json.JSONArray
import org.json.JSONObject

class MainActivity : Activity() {

    private lateinit var webView: WebView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        webView = WebView(this)
        webView.settings.javaScriptEnabled = true
        webView.settings.domStorageEnabled = true
        webView.webViewClient = WebViewClient()
        webView.addJavascriptInterface(
            AndroidBridge(this), "AndroidBridge"
        )

        setContentView(webView)
        webView.loadUrl("file:///android_asset/index.html")
    }

    class AndroidBridge(private val context: Context) {

        @JavascriptInterface
        fun getInstalledApps(): String {
            val result = JSONArray()
            val pm = context.packageManager

            val apps = pm.getInstalledApplications(
                PackageManager.GET_META_DATA
            )

            for (app in apps) {
                try {
                    val item = JSONObject()
                    item.put("name", pm.getApplicationLabel(app).toString())
                    item.put("pkg", app.packageName)
                    result.put(item)
                } catch (_: Exception) {
                }
            }

            return result.toString()
        }

        @JavascriptInterface
        fun launchApp(pkg: String): Boolean {
            return try {
                val intent = context.packageManager
                    .getLaunchIntentForPackage(pkg)
                if (intent != null) {
                    intent.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
                    context.startActivity(intent)
                    true
                } else false
            } catch (_: Exception) {
                false
            }
        }
    }
}
