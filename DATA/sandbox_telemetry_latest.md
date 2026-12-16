# sandbox_telemetry_parse — 2026-12-16 16:23:39 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3804301 lines=8299
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3709 |
| `process_role_sample` | 3709 |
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
| `chromeBrowserPssKb` | {'int': 3709} |
| `chromeGpuPssKb` | {'int': 3709} |
| `chromeOtherPssKb` | {'int': 3709} |
| `chromeProcesses` | {'int': 3709} |
| `chromeProfiles` | {'int': 3709} |
| `chromeRendererMaxPssKb` | {'int': 3709} |
| `chromeRendererPssKb` | {'int': 3709} |
| `chromeRenderers` | {'int': 3709} |
| `chromeTabs` | {'int': 3709} |
| `chromeTabsProbedProfiles` | {'int': 3709} |
| `chromeUtilityPssKb` | {'int': 3709} |
| `desktopPssKb` | {'int': 3709} |
| `hostPssKb` | {'int': 3709} |
| `kind` | {'str': 3709} |
| `memAvailableKb` | {'int': 3709} |
| `memTotalKb` | {'int': 3709} |
| `otherPssKb` | {'int': 3709} |
| `processes` | {'int': 3709} |
| `pssFallbackProcesses` | {'int': 3709} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3709} |
| `boundedLogPssKb` | {'int': 3709} |
| `boxNodeOtherPssKb` | {'int': 3709} |
| `cookiePersistPssKb` | {'int': 3709} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3709} |
| `execDaemonWindowProcesses` | {'int': 3709} |
| `execDaemonWindowPssKb` | {'int': 3709} |
| `kind` | {'str': 3709} |
| `playwrightServerPssKb` | {'int': 3709} |
| `playwrightWorkerPssKb` | {'int': 3709} |
| `sandHostPssKb` | {'int': 3709} |
| `sessionSyncPssKb` | {'int': 3709} |
| `supervisorPssKb` | {'int': 3709} |
| `uaGovernorPssKb` | {'int': 3709} |
| `unrecognizedNodeProcesses` | {'int': 3709} |
| `unrecognizedNodePssKb` | {'int': 3709} |
| `webBotAuthPssKb` | {'int': 3709} |
| `windowRouterPssKb` | {'int': 3709} |
| `xfcePanelPssKb` | {'int': 3709} |
| `xvfbPssKb` | {'int': 3709} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 871} |
| `kind` | {'str': 871} |
| `source` | {'str': 871} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3709 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
