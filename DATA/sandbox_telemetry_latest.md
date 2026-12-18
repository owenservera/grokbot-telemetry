# sandbox_telemetry_parse — 2026-12-18 13:38:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5843513 lines=12676
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5699 |
| `process_role_sample` | 5699 |
| `store_fuse_start` | 1268 |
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
| `chromeBrowserPssKb` | {'int': 5699} |
| `chromeGpuPssKb` | {'int': 5699} |
| `chromeOtherPssKb` | {'int': 5699} |
| `chromeProcesses` | {'int': 5699} |
| `chromeProfiles` | {'int': 5699} |
| `chromeRendererMaxPssKb` | {'int': 5699} |
| `chromeRendererPssKb` | {'int': 5699} |
| `chromeRenderers` | {'int': 5699} |
| `chromeTabs` | {'int': 5699} |
| `chromeTabsProbedProfiles` | {'int': 5699} |
| `chromeUtilityPssKb` | {'int': 5699} |
| `desktopPssKb` | {'int': 5699} |
| `hostPssKb` | {'int': 5699} |
| `kind` | {'str': 5699} |
| `memAvailableKb` | {'int': 5699} |
| `memTotalKb` | {'int': 5699} |
| `otherPssKb` | {'int': 5699} |
| `processes` | {'int': 5699} |
| `pssFallbackProcesses` | {'int': 5699} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5699} |
| `boundedLogPssKb` | {'int': 5699} |
| `boxNodeOtherPssKb` | {'int': 5699} |
| `cookiePersistPssKb` | {'int': 5699} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5699} |
| `execDaemonWindowProcesses` | {'int': 5699} |
| `execDaemonWindowPssKb` | {'int': 5699} |
| `kind` | {'str': 5699} |
| `playwrightServerPssKb` | {'int': 5699} |
| `playwrightWorkerPssKb` | {'int': 5699} |
| `sandHostPssKb` | {'int': 5699} |
| `sessionSyncPssKb` | {'int': 5699} |
| `supervisorPssKb` | {'int': 5699} |
| `uaGovernorPssKb` | {'int': 5699} |
| `unrecognizedNodeProcesses` | {'int': 5699} |
| `unrecognizedNodePssKb` | {'int': 5699} |
| `webBotAuthPssKb` | {'int': 5699} |
| `windowRouterPssKb` | {'int': 5699} |
| `xfcePanelPssKb` | {'int': 5699} |
| `xvfbPssKb` | {'int': 5699} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1268} |
| `kind` | {'str': 1268} |
| `source` | {'str': 1268} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5699 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
