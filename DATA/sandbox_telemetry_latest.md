# sandbox_telemetry_parse — 2026-12-16 03:20:33 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3232952 lines=7078
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3152 |
| `process_role_sample` | 3152 |
| `store_fuse_start` | 764 |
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
| `chromeBrowserPssKb` | {'int': 3152} |
| `chromeGpuPssKb` | {'int': 3152} |
| `chromeOtherPssKb` | {'int': 3152} |
| `chromeProcesses` | {'int': 3152} |
| `chromeProfiles` | {'int': 3152} |
| `chromeRendererMaxPssKb` | {'int': 3152} |
| `chromeRendererPssKb` | {'int': 3152} |
| `chromeRenderers` | {'int': 3152} |
| `chromeTabs` | {'int': 3152} |
| `chromeTabsProbedProfiles` | {'int': 3152} |
| `chromeUtilityPssKb` | {'int': 3152} |
| `desktopPssKb` | {'int': 3152} |
| `hostPssKb` | {'int': 3152} |
| `kind` | {'str': 3152} |
| `memAvailableKb` | {'int': 3152} |
| `memTotalKb` | {'int': 3152} |
| `otherPssKb` | {'int': 3152} |
| `processes` | {'int': 3152} |
| `pssFallbackProcesses` | {'int': 3152} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3152} |
| `boundedLogPssKb` | {'int': 3152} |
| `boxNodeOtherPssKb` | {'int': 3152} |
| `cookiePersistPssKb` | {'int': 3152} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3152} |
| `execDaemonWindowProcesses` | {'int': 3152} |
| `execDaemonWindowPssKb` | {'int': 3152} |
| `kind` | {'str': 3152} |
| `playwrightServerPssKb` | {'int': 3152} |
| `playwrightWorkerPssKb` | {'int': 3152} |
| `sandHostPssKb` | {'int': 3152} |
| `sessionSyncPssKb` | {'int': 3152} |
| `supervisorPssKb` | {'int': 3152} |
| `uaGovernorPssKb` | {'int': 3152} |
| `unrecognizedNodeProcesses` | {'int': 3152} |
| `unrecognizedNodePssKb` | {'int': 3152} |
| `webBotAuthPssKb` | {'int': 3152} |
| `windowRouterPssKb` | {'int': 3152} |
| `xfcePanelPssKb` | {'int': 3152} |
| `xvfbPssKb` | {'int': 3152} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 764} |
| `kind` | {'str': 764} |
| `source` | {'str': 764} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3152 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
