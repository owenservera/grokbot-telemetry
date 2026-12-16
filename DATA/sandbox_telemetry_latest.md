# sandbox_telemetry_parse — 2026-12-16 11:05:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3562558 lines=7786
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3473 |
| `process_role_sample` | 3473 |
| `store_fuse_start` | 830 |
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
| `chromeBrowserPssKb` | {'int': 3473} |
| `chromeGpuPssKb` | {'int': 3473} |
| `chromeOtherPssKb` | {'int': 3473} |
| `chromeProcesses` | {'int': 3473} |
| `chromeProfiles` | {'int': 3473} |
| `chromeRendererMaxPssKb` | {'int': 3473} |
| `chromeRendererPssKb` | {'int': 3473} |
| `chromeRenderers` | {'int': 3473} |
| `chromeTabs` | {'int': 3473} |
| `chromeTabsProbedProfiles` | {'int': 3473} |
| `chromeUtilityPssKb` | {'int': 3473} |
| `desktopPssKb` | {'int': 3473} |
| `hostPssKb` | {'int': 3473} |
| `kind` | {'str': 3473} |
| `memAvailableKb` | {'int': 3473} |
| `memTotalKb` | {'int': 3473} |
| `otherPssKb` | {'int': 3473} |
| `processes` | {'int': 3473} |
| `pssFallbackProcesses` | {'int': 3473} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3473} |
| `boundedLogPssKb` | {'int': 3473} |
| `boxNodeOtherPssKb` | {'int': 3473} |
| `cookiePersistPssKb` | {'int': 3473} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3473} |
| `execDaemonWindowProcesses` | {'int': 3473} |
| `execDaemonWindowPssKb` | {'int': 3473} |
| `kind` | {'str': 3473} |
| `playwrightServerPssKb` | {'int': 3473} |
| `playwrightWorkerPssKb` | {'int': 3473} |
| `sandHostPssKb` | {'int': 3473} |
| `sessionSyncPssKb` | {'int': 3473} |
| `supervisorPssKb` | {'int': 3473} |
| `uaGovernorPssKb` | {'int': 3473} |
| `unrecognizedNodeProcesses` | {'int': 3473} |
| `unrecognizedNodePssKb` | {'int': 3473} |
| `webBotAuthPssKb` | {'int': 3473} |
| `windowRouterPssKb` | {'int': 3473} |
| `xfcePanelPssKb` | {'int': 3473} |
| `xvfbPssKb` | {'int': 3473} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 830} |
| `kind` | {'str': 830} |
| `source` | {'str': 830} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3473 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
