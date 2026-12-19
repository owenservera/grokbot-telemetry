# sandbox_telemetry_parse — 2026-12-19 03:32:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6430360 lines=13950
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6273 |
| `process_role_sample` | 6273 |
| `store_fuse_start` | 1394 |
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
| `chromeBrowserPssKb` | {'int': 6273} |
| `chromeGpuPssKb` | {'int': 6273} |
| `chromeOtherPssKb` | {'int': 6273} |
| `chromeProcesses` | {'int': 6273} |
| `chromeProfiles` | {'int': 6273} |
| `chromeRendererMaxPssKb` | {'int': 6273} |
| `chromeRendererPssKb` | {'int': 6273} |
| `chromeRenderers` | {'int': 6273} |
| `chromeTabs` | {'int': 6273} |
| `chromeTabsProbedProfiles` | {'int': 6273} |
| `chromeUtilityPssKb` | {'int': 6273} |
| `desktopPssKb` | {'int': 6273} |
| `hostPssKb` | {'int': 6273} |
| `kind` | {'str': 6273} |
| `memAvailableKb` | {'int': 6273} |
| `memTotalKb` | {'int': 6273} |
| `otherPssKb` | {'int': 6273} |
| `processes` | {'int': 6273} |
| `pssFallbackProcesses` | {'int': 6273} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6273} |
| `boundedLogPssKb` | {'int': 6273} |
| `boxNodeOtherPssKb` | {'int': 6273} |
| `cookiePersistPssKb` | {'int': 6273} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6273} |
| `execDaemonWindowProcesses` | {'int': 6273} |
| `execDaemonWindowPssKb` | {'int': 6273} |
| `kind` | {'str': 6273} |
| `playwrightServerPssKb` | {'int': 6273} |
| `playwrightWorkerPssKb` | {'int': 6273} |
| `sandHostPssKb` | {'int': 6273} |
| `sessionSyncPssKb` | {'int': 6273} |
| `supervisorPssKb` | {'int': 6273} |
| `uaGovernorPssKb` | {'int': 6273} |
| `unrecognizedNodeProcesses` | {'int': 6273} |
| `unrecognizedNodePssKb` | {'int': 6273} |
| `webBotAuthPssKb` | {'int': 6273} |
| `windowRouterPssKb` | {'int': 6273} |
| `xfcePanelPssKb` | {'int': 6273} |
| `xvfbPssKb` | {'int': 6273} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1394} |
| `kind` | {'str': 1394} |
| `source` | {'str': 1394} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6273 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
