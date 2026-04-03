 (cd "$(git rev-parse --show-toplevel)" && git apply --3way <<'EOF' 
diff --git a/README.md b/README.md
new file mode 100644
index 0000000000000000000000000000000000000000..f0a19aa0388389f8c88eb1b0cd92be0f5b8a53dc
--- /dev/null
+++ b/README.md
@@ -0,0 +1,8 @@
+# Comparador Supermercados
+
+## Cómo descargar la app
+
+1. Ve al repositorio en GitHub y abre la pestaña **Actions**.
+2. Abre el workflow más reciente llamado **Build Windows Executable**.
+3. En la sección **Artifacts**, descarga el artifact **app-build**.
+4. Descomprime el archivo descargado y ejecuta `app.exe`.
 
EOF
)
