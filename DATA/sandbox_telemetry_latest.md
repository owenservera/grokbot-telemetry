# sandbox_telemetry_parse — 2026-12-16 13:49:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3677564 lines=8033
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3585 |
| `process_role_sample` | 3585 |
| `store_fuse_start` | 853 |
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
| `chromeBrowserPssKb` | {'int': 3585} |
| `chromeGpuPssKb` | {'int': 3585} |
| `chromeOtherPssKb` | {'int': 3585} |
| `chromeProcesses` | {'int': 3585} |
| `chromeProfiles` | {'int': 3585} |
| `chromeRendererMaxPssKb` | {'int': 3585} |
| `chromeRendererPssKb` | {'int': 3585} |
| `chromeRenderers` | {'int': 3585} |
| `chromeTabs` | {'int': 3585} |
| `chromeTabsProbedProfiles` | {'int': 3585} |
| `chromeUtilityPssKb` | {'int': 3585} |
| `desktopPssKb` | {'int': 3585} |
| `hostPssKb` | {'int': 3585} |
| `kind` | {'str': 3585} |
| `memAvailableKb` | {'int': 3585} |
| `memTotalKb` | {'int': 3585} |
| `otherPssKb` | {'int': 3585} |
| `processes` | {'int': 3585} |
| `pssFallbackProcesses` | {'int': 3585} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3585} |
| `boundedLogPssKb` | {'int': 3585} |
| `boxNodeOtherPssKb` | {'int': 3585} |
| `cookiePersistPssKb` | {'int': 3585} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3585} |
| `execDaemonWindowProcesses` | {'int': 3585} |
| `execDaemonWindowPssKb` | {'int': 3585} |
| `kind` | {'str': 3585} |
| `playwrightServerPssKb` | {'int': 3585} |
| `playwrightWorkerPssKb` | {'int': 3585} |
| `sandHostPssKb` | {'int': 3585} |
| `sessionSyncPssKb` | {'int': 3585} |
| `supervisorPssKb` | {'int': 3585} |
| `uaGovernorPssKb` | {'int': 3585} |
| `unrecognizedNodeProcesses` | {'int': 3585} |
| `unrecognizedNodePssKb` | {'int': 3585} |
| `webBotAuthPssKb` | {'int': 3585} |
| `windowRouterPssKb` | {'int': 3585} |
| `xfcePanelPssKb` | {'int': 3585} |
| `xvfbPssKb` | {'int': 3585} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 853} |
| `kind` | {'str': 853} |
| `source` | {'str': 853} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3585 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
