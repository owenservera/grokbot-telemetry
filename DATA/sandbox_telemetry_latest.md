# sandbox_telemetry_parse — 2026-12-17 03:32:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4319882 lines=9397
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4212 |
| `process_role_sample` | 4212 |
| `store_fuse_start` | 963 |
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
| `chromeBrowserPssKb` | {'int': 4212} |
| `chromeGpuPssKb` | {'int': 4212} |
| `chromeOtherPssKb` | {'int': 4212} |
| `chromeProcesses` | {'int': 4212} |
| `chromeProfiles` | {'int': 4212} |
| `chromeRendererMaxPssKb` | {'int': 4212} |
| `chromeRendererPssKb` | {'int': 4212} |
| `chromeRenderers` | {'int': 4212} |
| `chromeTabs` | {'int': 4212} |
| `chromeTabsProbedProfiles` | {'int': 4212} |
| `chromeUtilityPssKb` | {'int': 4212} |
| `desktopPssKb` | {'int': 4212} |
| `hostPssKb` | {'int': 4212} |
| `kind` | {'str': 4212} |
| `memAvailableKb` | {'int': 4212} |
| `memTotalKb` | {'int': 4212} |
| `otherPssKb` | {'int': 4212} |
| `processes` | {'int': 4212} |
| `pssFallbackProcesses` | {'int': 4212} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4212} |
| `boundedLogPssKb` | {'int': 4212} |
| `boxNodeOtherPssKb` | {'int': 4212} |
| `cookiePersistPssKb` | {'int': 4212} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4212} |
| `execDaemonWindowProcesses` | {'int': 4212} |
| `execDaemonWindowPssKb` | {'int': 4212} |
| `kind` | {'str': 4212} |
| `playwrightServerPssKb` | {'int': 4212} |
| `playwrightWorkerPssKb` | {'int': 4212} |
| `sandHostPssKb` | {'int': 4212} |
| `sessionSyncPssKb` | {'int': 4212} |
| `supervisorPssKb` | {'int': 4212} |
| `uaGovernorPssKb` | {'int': 4212} |
| `unrecognizedNodeProcesses` | {'int': 4212} |
| `unrecognizedNodePssKb` | {'int': 4212} |
| `webBotAuthPssKb` | {'int': 4212} |
| `windowRouterPssKb` | {'int': 4212} |
| `xfcePanelPssKb` | {'int': 4212} |
| `xvfbPssKb` | {'int': 4212} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 963} |
| `kind` | {'str': 963} |
| `source` | {'str': 963} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4212 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
