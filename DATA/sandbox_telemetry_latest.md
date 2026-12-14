# sandbox_telemetry_parse — 2026-12-14 19:46:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1874300 lines=4132
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1830 |
| `process_role_sample` | 1830 |
| `store_fuse_start` | 464 |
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
| `chromeBrowserPssKb` | {'int': 1830} |
| `chromeGpuPssKb` | {'int': 1830} |
| `chromeOtherPssKb` | {'int': 1830} |
| `chromeProcesses` | {'int': 1830} |
| `chromeProfiles` | {'int': 1830} |
| `chromeRendererMaxPssKb` | {'int': 1830} |
| `chromeRendererPssKb` | {'int': 1830} |
| `chromeRenderers` | {'int': 1830} |
| `chromeTabs` | {'int': 1830} |
| `chromeTabsProbedProfiles` | {'int': 1830} |
| `chromeUtilityPssKb` | {'int': 1830} |
| `desktopPssKb` | {'int': 1830} |
| `hostPssKb` | {'int': 1830} |
| `kind` | {'str': 1830} |
| `memAvailableKb` | {'int': 1830} |
| `memTotalKb` | {'int': 1830} |
| `otherPssKb` | {'int': 1830} |
| `processes` | {'int': 1830} |
| `pssFallbackProcesses` | {'int': 1830} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1830} |
| `boundedLogPssKb` | {'int': 1830} |
| `boxNodeOtherPssKb` | {'int': 1830} |
| `cookiePersistPssKb` | {'int': 1830} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 1830} |
| `execDaemonWindowProcesses` | {'int': 1830} |
| `execDaemonWindowPssKb` | {'int': 1830} |
| `kind` | {'str': 1830} |
| `playwrightServerPssKb` | {'int': 1830} |
| `playwrightWorkerPssKb` | {'int': 1830} |
| `sandHostPssKb` | {'int': 1830} |
| `sessionSyncPssKb` | {'int': 1830} |
| `supervisorPssKb` | {'int': 1830} |
| `uaGovernorPssKb` | {'int': 1830} |
| `unrecognizedNodeProcesses` | {'int': 1830} |
| `unrecognizedNodePssKb` | {'int': 1830} |
| `webBotAuthPssKb` | {'int': 1830} |
| `windowRouterPssKb` | {'int': 1830} |
| `xfcePanelPssKb` | {'int': 1830} |
| `xvfbPssKb` | {'int': 1830} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 464} |
| `kind` | {'str': 464} |
| `source` | {'str': 464} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1830 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
