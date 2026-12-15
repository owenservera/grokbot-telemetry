# sandbox_telemetry_parse — 2026-12-15 15:39:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2722922 lines=5973
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2656 |
| `process_role_sample` | 2656 |
| `store_fuse_start` | 653 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2656} |
| `chromeGpuPssKb` | {'int': 2656} |
| `chromeOtherPssKb` | {'int': 2656} |
| `chromeProcesses` | {'int': 2656} |
| `chromeProfiles` | {'int': 2656} |
| `chromeRendererMaxPssKb` | {'int': 2656} |
| `chromeRendererPssKb` | {'int': 2656} |
| `chromeRenderers` | {'int': 2656} |
| `chromeTabs` | {'int': 2656} |
| `chromeTabsProbedProfiles` | {'int': 2656} |
| `chromeUtilityPssKb` | {'int': 2656} |
| `desktopPssKb` | {'int': 2656} |
| `hostPssKb` | {'int': 2656} |
| `kind` | {'str': 2656} |
| `memAvailableKb` | {'int': 2656} |
| `memTotalKb` | {'int': 2656} |
| `otherPssKb` | {'int': 2656} |
| `processes` | {'int': 2656} |
| `pssFallbackProcesses` | {'int': 2656} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2656} |
| `boundedLogPssKb` | {'int': 2656} |
| `boxNodeOtherPssKb` | {'int': 2656} |
| `cookiePersistPssKb` | {'int': 2656} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2656} |
| `execDaemonWindowProcesses` | {'int': 2656} |
| `execDaemonWindowPssKb` | {'int': 2656} |
| `kind` | {'str': 2656} |
| `playwrightServerPssKb` | {'int': 2656} |
| `playwrightWorkerPssKb` | {'int': 2656} |
| `sandHostPssKb` | {'int': 2656} |
| `sessionSyncPssKb` | {'int': 2656} |
| `supervisorPssKb` | {'int': 2656} |
| `uaGovernorPssKb` | {'int': 2656} |
| `unrecognizedNodeProcesses` | {'int': 2656} |
| `unrecognizedNodePssKb` | {'int': 2656} |
| `webBotAuthPssKb` | {'int': 2656} |
| `windowRouterPssKb` | {'int': 2656} |
| `xfcePanelPssKb` | {'int': 2656} |
| `xvfbPssKb` | {'int': 2656} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 653} |
| `kind` | {'str': 653} |
| `source` | {'str': 653} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2656 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
