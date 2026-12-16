# sandbox_telemetry_parse — 2026-12-16 06:27:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3361567 lines=7357
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3277 |
| `process_role_sample` | 3277 |
| `store_fuse_start` | 793 |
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
| `chromeBrowserPssKb` | {'int': 3277} |
| `chromeGpuPssKb` | {'int': 3277} |
| `chromeOtherPssKb` | {'int': 3277} |
| `chromeProcesses` | {'int': 3277} |
| `chromeProfiles` | {'int': 3277} |
| `chromeRendererMaxPssKb` | {'int': 3277} |
| `chromeRendererPssKb` | {'int': 3277} |
| `chromeRenderers` | {'int': 3277} |
| `chromeTabs` | {'int': 3277} |
| `chromeTabsProbedProfiles` | {'int': 3277} |
| `chromeUtilityPssKb` | {'int': 3277} |
| `desktopPssKb` | {'int': 3277} |
| `hostPssKb` | {'int': 3277} |
| `kind` | {'str': 3277} |
| `memAvailableKb` | {'int': 3277} |
| `memTotalKb` | {'int': 3277} |
| `otherPssKb` | {'int': 3277} |
| `processes` | {'int': 3277} |
| `pssFallbackProcesses` | {'int': 3277} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3277} |
| `boundedLogPssKb` | {'int': 3277} |
| `boxNodeOtherPssKb` | {'int': 3277} |
| `cookiePersistPssKb` | {'int': 3277} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3277} |
| `execDaemonWindowProcesses` | {'int': 3277} |
| `execDaemonWindowPssKb` | {'int': 3277} |
| `kind` | {'str': 3277} |
| `playwrightServerPssKb` | {'int': 3277} |
| `playwrightWorkerPssKb` | {'int': 3277} |
| `sandHostPssKb` | {'int': 3277} |
| `sessionSyncPssKb` | {'int': 3277} |
| `supervisorPssKb` | {'int': 3277} |
| `uaGovernorPssKb` | {'int': 3277} |
| `unrecognizedNodeProcesses` | {'int': 3277} |
| `unrecognizedNodePssKb` | {'int': 3277} |
| `webBotAuthPssKb` | {'int': 3277} |
| `windowRouterPssKb` | {'int': 3277} |
| `xfcePanelPssKb` | {'int': 3277} |
| `xvfbPssKb` | {'int': 3277} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 793} |
| `kind` | {'str': 793} |
| `source` | {'str': 793} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3277 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
