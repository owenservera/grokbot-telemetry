# sandbox_telemetry_parse — 2026-12-18 06:04:12 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5522427 lines=11979
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5385 |
| `process_role_sample` | 5385 |
| `store_fuse_start` | 1199 |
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
| `chromeBrowserPssKb` | {'int': 5385} |
| `chromeGpuPssKb` | {'int': 5385} |
| `chromeOtherPssKb` | {'int': 5385} |
| `chromeProcesses` | {'int': 5385} |
| `chromeProfiles` | {'int': 5385} |
| `chromeRendererMaxPssKb` | {'int': 5385} |
| `chromeRendererPssKb` | {'int': 5385} |
| `chromeRenderers` | {'int': 5385} |
| `chromeTabs` | {'int': 5385} |
| `chromeTabsProbedProfiles` | {'int': 5385} |
| `chromeUtilityPssKb` | {'int': 5385} |
| `desktopPssKb` | {'int': 5385} |
| `hostPssKb` | {'int': 5385} |
| `kind` | {'str': 5385} |
| `memAvailableKb` | {'int': 5385} |
| `memTotalKb` | {'int': 5385} |
| `otherPssKb` | {'int': 5385} |
| `processes` | {'int': 5385} |
| `pssFallbackProcesses` | {'int': 5385} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5385} |
| `boundedLogPssKb` | {'int': 5385} |
| `boxNodeOtherPssKb` | {'int': 5385} |
| `cookiePersistPssKb` | {'int': 5385} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5385} |
| `execDaemonWindowProcesses` | {'int': 5385} |
| `execDaemonWindowPssKb` | {'int': 5385} |
| `kind` | {'str': 5385} |
| `playwrightServerPssKb` | {'int': 5385} |
| `playwrightWorkerPssKb` | {'int': 5385} |
| `sandHostPssKb` | {'int': 5385} |
| `sessionSyncPssKb` | {'int': 5385} |
| `supervisorPssKb` | {'int': 5385} |
| `uaGovernorPssKb` | {'int': 5385} |
| `unrecognizedNodeProcesses` | {'int': 5385} |
| `unrecognizedNodePssKb` | {'int': 5385} |
| `webBotAuthPssKb` | {'int': 5385} |
| `windowRouterPssKb` | {'int': 5385} |
| `xfcePanelPssKb` | {'int': 5385} |
| `xvfbPssKb` | {'int': 5385} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1199} |
| `kind` | {'str': 1199} |
| `source` | {'str': 1199} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5385 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
