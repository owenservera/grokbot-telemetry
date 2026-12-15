# sandbox_telemetry_parse — 2026-12-16 00:53:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3131914 lines=6856
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3054 |
| `process_role_sample` | 3054 |
| `store_fuse_start` | 738 |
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
| `chromeBrowserPssKb` | {'int': 3054} |
| `chromeGpuPssKb` | {'int': 3054} |
| `chromeOtherPssKb` | {'int': 3054} |
| `chromeProcesses` | {'int': 3054} |
| `chromeProfiles` | {'int': 3054} |
| `chromeRendererMaxPssKb` | {'int': 3054} |
| `chromeRendererPssKb` | {'int': 3054} |
| `chromeRenderers` | {'int': 3054} |
| `chromeTabs` | {'int': 3054} |
| `chromeTabsProbedProfiles` | {'int': 3054} |
| `chromeUtilityPssKb` | {'int': 3054} |
| `desktopPssKb` | {'int': 3054} |
| `hostPssKb` | {'int': 3054} |
| `kind` | {'str': 3054} |
| `memAvailableKb` | {'int': 3054} |
| `memTotalKb` | {'int': 3054} |
| `otherPssKb` | {'int': 3054} |
| `processes` | {'int': 3054} |
| `pssFallbackProcesses` | {'int': 3054} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3054} |
| `boundedLogPssKb` | {'int': 3054} |
| `boxNodeOtherPssKb` | {'int': 3054} |
| `cookiePersistPssKb` | {'int': 3054} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3054} |
| `execDaemonWindowProcesses` | {'int': 3054} |
| `execDaemonWindowPssKb` | {'int': 3054} |
| `kind` | {'str': 3054} |
| `playwrightServerPssKb` | {'int': 3054} |
| `playwrightWorkerPssKb` | {'int': 3054} |
| `sandHostPssKb` | {'int': 3054} |
| `sessionSyncPssKb` | {'int': 3054} |
| `supervisorPssKb` | {'int': 3054} |
| `uaGovernorPssKb` | {'int': 3054} |
| `unrecognizedNodeProcesses` | {'int': 3054} |
| `unrecognizedNodePssKb` | {'int': 3054} |
| `webBotAuthPssKb` | {'int': 3054} |
| `windowRouterPssKb` | {'int': 3054} |
| `xfcePanelPssKb` | {'int': 3054} |
| `xvfbPssKb` | {'int': 3054} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 738} |
| `kind` | {'str': 738} |
| `source` | {'str': 738} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3054 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
