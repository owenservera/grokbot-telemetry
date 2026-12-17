# sandbox_telemetry_parse — 2026-12-17 04:21:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4356872 lines=9477
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4248 |
| `process_role_sample` | 4248 |
| `store_fuse_start` | 971 |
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
| `chromeBrowserPssKb` | {'int': 4248} |
| `chromeGpuPssKb` | {'int': 4248} |
| `chromeOtherPssKb` | {'int': 4248} |
| `chromeProcesses` | {'int': 4248} |
| `chromeProfiles` | {'int': 4248} |
| `chromeRendererMaxPssKb` | {'int': 4248} |
| `chromeRendererPssKb` | {'int': 4248} |
| `chromeRenderers` | {'int': 4248} |
| `chromeTabs` | {'int': 4248} |
| `chromeTabsProbedProfiles` | {'int': 4248} |
| `chromeUtilityPssKb` | {'int': 4248} |
| `desktopPssKb` | {'int': 4248} |
| `hostPssKb` | {'int': 4248} |
| `kind` | {'str': 4248} |
| `memAvailableKb` | {'int': 4248} |
| `memTotalKb` | {'int': 4248} |
| `otherPssKb` | {'int': 4248} |
| `processes` | {'int': 4248} |
| `pssFallbackProcesses` | {'int': 4248} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4248} |
| `boundedLogPssKb` | {'int': 4248} |
| `boxNodeOtherPssKb` | {'int': 4248} |
| `cookiePersistPssKb` | {'int': 4248} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4248} |
| `execDaemonWindowProcesses` | {'int': 4248} |
| `execDaemonWindowPssKb` | {'int': 4248} |
| `kind` | {'str': 4248} |
| `playwrightServerPssKb` | {'int': 4248} |
| `playwrightWorkerPssKb` | {'int': 4248} |
| `sandHostPssKb` | {'int': 4248} |
| `sessionSyncPssKb` | {'int': 4248} |
| `supervisorPssKb` | {'int': 4248} |
| `uaGovernorPssKb` | {'int': 4248} |
| `unrecognizedNodeProcesses` | {'int': 4248} |
| `unrecognizedNodePssKb` | {'int': 4248} |
| `webBotAuthPssKb` | {'int': 4248} |
| `windowRouterPssKb` | {'int': 4248} |
| `xfcePanelPssKb` | {'int': 4248} |
| `xvfbPssKb` | {'int': 4248} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 971} |
| `kind` | {'str': 971} |
| `source` | {'str': 971} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4248 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
