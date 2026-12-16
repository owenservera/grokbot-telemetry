# sandbox_telemetry_parse — 2026-12-16 16:24:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3805313 lines=8301
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3710 |
| `process_role_sample` | 3710 |
| `store_fuse_start` | 871 |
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
| `chromeBrowserPssKb` | {'int': 3710} |
| `chromeGpuPssKb` | {'int': 3710} |
| `chromeOtherPssKb` | {'int': 3710} |
| `chromeProcesses` | {'int': 3710} |
| `chromeProfiles` | {'int': 3710} |
| `chromeRendererMaxPssKb` | {'int': 3710} |
| `chromeRendererPssKb` | {'int': 3710} |
| `chromeRenderers` | {'int': 3710} |
| `chromeTabs` | {'int': 3710} |
| `chromeTabsProbedProfiles` | {'int': 3710} |
| `chromeUtilityPssKb` | {'int': 3710} |
| `desktopPssKb` | {'int': 3710} |
| `hostPssKb` | {'int': 3710} |
| `kind` | {'str': 3710} |
| `memAvailableKb` | {'int': 3710} |
| `memTotalKb` | {'int': 3710} |
| `otherPssKb` | {'int': 3710} |
| `processes` | {'int': 3710} |
| `pssFallbackProcesses` | {'int': 3710} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3710} |
| `boundedLogPssKb` | {'int': 3710} |
| `boxNodeOtherPssKb` | {'int': 3710} |
| `cookiePersistPssKb` | {'int': 3710} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3710} |
| `execDaemonWindowProcesses` | {'int': 3710} |
| `execDaemonWindowPssKb` | {'int': 3710} |
| `kind` | {'str': 3710} |
| `playwrightServerPssKb` | {'int': 3710} |
| `playwrightWorkerPssKb` | {'int': 3710} |
| `sandHostPssKb` | {'int': 3710} |
| `sessionSyncPssKb` | {'int': 3710} |
| `supervisorPssKb` | {'int': 3710} |
| `uaGovernorPssKb` | {'int': 3710} |
| `unrecognizedNodeProcesses` | {'int': 3710} |
| `unrecognizedNodePssKb` | {'int': 3710} |
| `webBotAuthPssKb` | {'int': 3710} |
| `windowRouterPssKb` | {'int': 3710} |
| `xfcePanelPssKb` | {'int': 3710} |
| `xvfbPssKb` | {'int': 3710} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 871} |
| `kind` | {'str': 871} |
| `source` | {'str': 871} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3710 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
