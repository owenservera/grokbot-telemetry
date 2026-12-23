# sandbox_telemetry_parse — 2026-12-23 05:53:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8268110 lines=17933
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8065 |
| `process_role_sample` | 8065 |
| `store_fuse_start` | 1791 |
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
| `chromeBrowserPssKb` | {'int': 8065} |
| `chromeGpuPssKb` | {'int': 8065} |
| `chromeOtherPssKb` | {'int': 8065} |
| `chromeProcesses` | {'int': 8065} |
| `chromeProfiles` | {'int': 8065} |
| `chromeRendererMaxPssKb` | {'int': 8065} |
| `chromeRendererPssKb` | {'int': 8065} |
| `chromeRenderers` | {'int': 8065} |
| `chromeTabs` | {'int': 8065} |
| `chromeTabsProbedProfiles` | {'int': 8065} |
| `chromeUtilityPssKb` | {'int': 8065} |
| `desktopPssKb` | {'int': 8065} |
| `hostPssKb` | {'int': 8065} |
| `kind` | {'str': 8065} |
| `memAvailableKb` | {'int': 8065} |
| `memTotalKb` | {'int': 8065} |
| `otherPssKb` | {'int': 8065} |
| `processes` | {'int': 8065} |
| `pssFallbackProcesses` | {'int': 8065} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8065} |
| `boundedLogPssKb` | {'int': 8065} |
| `boxNodeOtherPssKb` | {'int': 8065} |
| `cookiePersistPssKb` | {'int': 8065} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8065} |
| `execDaemonWindowProcesses` | {'int': 8065} |
| `execDaemonWindowPssKb` | {'int': 8065} |
| `kind` | {'str': 8065} |
| `playwrightServerPssKb` | {'int': 8065} |
| `playwrightWorkerPssKb` | {'int': 8065} |
| `sandHostPssKb` | {'int': 8065} |
| `sessionSyncPssKb` | {'int': 8065} |
| `supervisorPssKb` | {'int': 8065} |
| `uaGovernorPssKb` | {'int': 8065} |
| `unrecognizedNodeProcesses` | {'int': 8065} |
| `unrecognizedNodePssKb` | {'int': 8065} |
| `webBotAuthPssKb` | {'int': 8065} |
| `windowRouterPssKb` | {'int': 8065} |
| `xfcePanelPssKb` | {'int': 8065} |
| `xvfbPssKb` | {'int': 8065} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1791} |
| `kind` | {'str': 1791} |
| `source` | {'str': 1791} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8065 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
