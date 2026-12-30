# kerala-bus-transport-life
import os, zipfile p="/mnt/data/KeralaTransportLife-Android.zip" print(os.path.exists(p), os.path.getsize(p) if os.path.exists(p) else None) if os.path.exists(p):     z=zipfile.ZipFile(p)     for n in z.namelist()[:80]:         print(n)
