# sandbox_telemetry_parse — 2026-12-15 21:40:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2995881 lines=6558
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2922 |
| `process_role_sample` | 2922 |
| `store_fuse_start` | 704 |
| `egress_tunnel` | 5 |
| `boot_stage` | 4 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 5} |
| `exitStatus` | {'int': 2} |
| `kind` | {'str': 5} |
| `outcome` | {'str': 5} |
| `runtimeS` | {'int': 2} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 2922} |
| `chromeGpuPssKb` | {'int': 2922} |
| `chromeOtherPssKb` | {'int': 2922} |
| `chromeProcesses` | {'int': 2922} |
| `chromeProfiles` | {'int': 2922} |
| `chromeRendererMaxPssKb` | {'int': 2922} |
| `chromeRendererPssKb` | {'int': 2922} |
| `chromeRenderers` | {'int': 2922} |
| `chromeTabs` | {'int': 2922} |
| `chromeTabsProbedProfiles` | {'int': 2922} |
| `chromeUtilityPssKb` | {'int': 2922} |
| `desktopPssKb` | {'int': 2922} |
| `hostPssKb` | {'int': 2922} |
| `kind` | {'str': 2922} |
| `memAvailableKb` | {'int': 2922} |
| `memTotalKb` | {'int': 2922} |
| `otherPssKb` | {'int': 2922} |
| `processes` | {'int': 2922} |
| `pssFallbackProcesses` | {'int': 2922} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2922} |
| `boundedLogPssKb` | {'int': 2922} |
| `boxNodeOtherPssKb` | {'int': 2922} |
| `cookiePersistPssKb` | {'int': 2922} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2922} |
| `execDaemonWindowProcesses` | {'int': 2922} |
| `execDaemonWindowPssKb` | {'int': 2922} |
| `kind` | {'str': 2922} |
| `playwrightServerPssKb` | {'int': 2922} |
| `playwrightWorkerPssKb` | {'int': 2922} |
| `sandHostPssKb` | {'int': 2922} |
| `sessionSyncPssKb` | {'int': 2922} |
| `supervisorPssKb` | {'int': 2922} |
| `uaGovernorPssKb` | {'int': 2922} |
| `unrecognizedNodeProcesses` | {'int': 2922} |
| `unrecognizedNodePssKb` | {'int': 2922} |
| `webBotAuthPssKb` | {'int': 2922} |
| `windowRouterPssKb` | {'int': 2922} |
| `xfcePanelPssKb` | {'int': 2922} |
| `xvfbPssKb` | {'int': 2922} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 704} |
| `kind` | {'str': 704} |
| `source` | {'str': 704} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2922 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
