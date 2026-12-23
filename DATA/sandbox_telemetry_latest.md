# sandbox_telemetry_parse — 2026-12-23 05:15:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8240497 lines=17875
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8038 |
| `process_role_sample` | 8038 |
| `store_fuse_start` | 1787 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 8038} |
| `chromeGpuPssKb` | {'int': 8038} |
| `chromeOtherPssKb` | {'int': 8038} |
| `chromeProcesses` | {'int': 8038} |
| `chromeProfiles` | {'int': 8038} |
| `chromeRendererMaxPssKb` | {'int': 8038} |
| `chromeRendererPssKb` | {'int': 8038} |
| `chromeRenderers` | {'int': 8038} |
| `chromeTabs` | {'int': 8038} |
| `chromeTabsProbedProfiles` | {'int': 8038} |
| `chromeUtilityPssKb` | {'int': 8038} |
| `desktopPssKb` | {'int': 8038} |
| `hostPssKb` | {'int': 8038} |
| `kind` | {'str': 8038} |
| `memAvailableKb` | {'int': 8038} |
| `memTotalKb` | {'int': 8038} |
| `otherPssKb` | {'int': 8038} |
| `processes` | {'int': 8038} |
| `pssFallbackProcesses` | {'int': 8038} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8038} |
| `boundedLogPssKb` | {'int': 8038} |
| `boxNodeOtherPssKb` | {'int': 8038} |
| `cookiePersistPssKb` | {'int': 8038} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8038} |
| `execDaemonWindowProcesses` | {'int': 8038} |
| `execDaemonWindowPssKb` | {'int': 8038} |
| `kind` | {'str': 8038} |
| `playwrightServerPssKb` | {'int': 8038} |
| `playwrightWorkerPssKb` | {'int': 8038} |
| `sandHostPssKb` | {'int': 8038} |
| `sessionSyncPssKb` | {'int': 8038} |
| `supervisorPssKb` | {'int': 8038} |
| `uaGovernorPssKb` | {'int': 8038} |
| `unrecognizedNodeProcesses` | {'int': 8038} |
| `unrecognizedNodePssKb` | {'int': 8038} |
| `webBotAuthPssKb` | {'int': 8038} |
| `windowRouterPssKb` | {'int': 8038} |
| `xfcePanelPssKb` | {'int': 8038} |
| `xvfbPssKb` | {'int': 8038} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1787} |
| `kind` | {'str': 1787} |
| `source` | {'str': 1787} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8038 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
