# GEOINT & Digital Image Forensics

A two-part lab I ran on Kali Linux in December 2026. First I worked out where a public photo was taken. Then I showed how easily image metadata can be faked and removed, and why investigators can't trust it on its own.

**Full report:** [GEOINT-Image-Forensics-Report.pdf](GEOINT-Image-Forensics-Report.pdf). It's 16 pages, with a screenshot of every step.

## Case 001: Geolocate a public photo

**Question:** Where was this photo taken, and can the file's metadata prove it?

| Step | Tool | Result |
| --- | --- | --- |
| Downloaded a public photo from Unsplash (photo ID `tT4mUnA_M7w`) | Browser | Reference file `sample.jpg` |
| Read the metadata | `exiftool sample.jpg` and `exiftool -gps:all sample.jpg` | JPEG, 8000 × 4500, ICC color profile, **no GPS data** |
| Recorded the file's fingerprint | `sha256sum` | Hash saved and re-checked: `sample.jpg: OK` |
| Compared the scene with satellite imagery | Google Maps | Monument shape, brick plaza, reflecting pool and gardens all match |
| Ran a reverse image search | Google Lens | Found the matching Unsplash listing |
| Checked the source listing | Unsplash | Photographer credited, published August 6, 2025 |

**Finding:** The photo shows the National Martyrs' Memorial in Savar, Bangladesh. I'm highly confident in that from the visual and satellite comparison. The metadata alone could not establish the location, the camera, or when the photo was taken.

## Case 002: Fake the metadata, then remove it

**Question:** Can metadata be trusted as evidence?

1. Copied the reference image to a working file, so the original was never touched.
2. Wrote fake EXIF tags into the copy (Artist "Forensics Training", Make "Training Camera", Model "Demo-001", date 2025:01:01) and read them back.
3. Confirmed that the copy's SHA-256 hash changed while the original still checked `OK`.
4. Stripped the EXIF, XMP and IPTC data from a third copy and confirmed the tags were gone.

```bash
exiftool -overwrite_original -EXIF:all= -XMP:all= -IPTC:all= working/sanitized.jpg
sha256sum original/sample.jpg working/test.jpg working/sanitized.jpg
sha256sum -c evidence/original-sha256.txt
```

**Finding:** Anyone can edit metadata in seconds, so it has to be backed up by other evidence. A changed hash proves the file changed, but not what changed. After sanitizing, the cleaned copy's hash matched the original exactly.

## Skills shown

- Metadata extraction and removal with ExifTool
- Evidence integrity with SHA-256 hashes
- Keeping the original separate from working copies
- Geolocation with satellite imagery and reverse image search
- Source attribution
- Linux command line

## Scope

I used a public landmark photo and my own lab copies only. This is an educational exercise, not a certified forensic examination. The report's appendix also covers a storage problem in my virtual machine that I fixed during the lab, by expanding the disk and adding swap space.

Photo by Md Rumon Munshi on Unsplash, used under the Unsplash License.
