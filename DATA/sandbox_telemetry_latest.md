# sandbox_telemetry_parse — 2026-12-15 11:42:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2552376 lines=5603
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2490 |
| `process_role_sample` | 2490 |
| `store_fuse_start` | 615 |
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
| `chromeBrowserPssKb` | {'int': 2490} |
| `chromeGpuPssKb` | {'int': 2490} |
| `chromeOtherPssKb` | {'int': 2490} |
| `chromeProcesses` | {'int': 2490} |
| `chromeProfiles` | {'int': 2490} |
| `chromeRendererMaxPssKb` | {'int': 2490} |
| `chromeRendererPssKb` | {'int': 2490} |
| `chromeRenderers` | {'int': 2490} |
| `chromeTabs` | {'int': 2490} |
| `chromeTabsProbedProfiles` | {'int': 2490} |
| `chromeUtilityPssKb` | {'int': 2490} |
| `desktopPssKb` | {'int': 2490} |
| `hostPssKb` | {'int': 2490} |
| `kind` | {'str': 2490} |
| `memAvailableKb` | {'int': 2490} |
| `memTotalKb` | {'int': 2490} |
| `otherPssKb` | {'int': 2490} |
| `processes` | {'int': 2490} |
| `pssFallbackProcesses` | {'int': 2490} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2490} |
| `boundedLogPssKb` | {'int': 2490} |
| `boxNodeOtherPssKb` | {'int': 2490} |
| `cookiePersistPssKb` | {'int': 2490} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2490} |
| `execDaemonWindowProcesses` | {'int': 2490} |
| `execDaemonWindowPssKb` | {'int': 2490} |
| `kind` | {'str': 2490} |
| `playwrightServerPssKb` | {'int': 2490} |
| `playwrightWorkerPssKb` | {'int': 2490} |
| `sandHostPssKb` | {'int': 2490} |
| `sessionSyncPssKb` | {'int': 2490} |
| `supervisorPssKb` | {'int': 2490} |
| `uaGovernorPssKb` | {'int': 2490} |
| `unrecognizedNodeProcesses` | {'int': 2490} |
| `unrecognizedNodePssKb` | {'int': 2490} |
| `webBotAuthPssKb` | {'int': 2490} |
| `windowRouterPssKb` | {'int': 2490} |
| `xfcePanelPssKb` | {'int': 2490} |
| `xvfbPssKb` | {'int': 2490} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 615} |
| `kind` | {'str': 615} |
| `source` | {'str': 615} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2490 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
