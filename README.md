# Certifications

A single page listing my certifications and completed training, each linked to the issuer's own verification page.

**Live page:** https://enriquegiottonini.github.io/certifications/

## Adding a credential

Add one entry to the `credentials` list in [`certs.json`](certs.json) and push. The page updates itself.

```json
{
  "name": "AWS Certified Solutions Architect – Associate",
  "issuer": "AWS",
  "type": "certification",
  "issued": "2027-03-01",
  "expires": "2030-03-01",
  "url": "https://www.credly.com/badges/<badge-id>",
  "image": "badges/aws-solutions-architect.png"
}
```

| Field | Values |
|---|---|
| `type` | `certification` (proctored exam), `training`, `course`, `track` |
| `issuer` | `AWS`, `NVIDIA`, `DataCamp`, `Coursera`, `edX`, or any new name |
| `issued` / `expires` | `YYYY-MM-DD` (optional) |
| `topic` | DataCamp courses only: one of the names in `topics` |
| `image` | Optional badge image, e.g. `badges/aws-solutions-architect.png` (put the file in `badges/`). It shows in the badge row above its section. |


## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.
