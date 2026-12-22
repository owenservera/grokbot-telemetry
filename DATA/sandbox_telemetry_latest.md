# sandbox_telemetry_parse — 2026-12-22 07:19:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7353623 lines=15948
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7176 |
| `process_role_sample` | 7176 |
| `store_fuse_start` | 1584 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 7176} |
| `chromeGpuPssKb` | {'int': 7176} |
| `chromeOtherPssKb` | {'int': 7176} |
| `chromeProcesses` | {'int': 7176} |
| `chromeProfiles` | {'int': 7176} |
| `chromeRendererMaxPssKb` | {'int': 7176} |
| `chromeRendererPssKb` | {'int': 7176} |
| `chromeRenderers` | {'int': 7176} |
| `chromeTabs` | {'int': 7176} |
| `chromeTabsProbedProfiles` | {'int': 7176} |
| `chromeUtilityPssKb` | {'int': 7176} |
| `desktopPssKb` | {'int': 7176} |
| `hostPssKb` | {'int': 7176} |
| `kind` | {'str': 7176} |
| `memAvailableKb` | {'int': 7176} |
| `memTotalKb` | {'int': 7176} |
| `otherPssKb` | {'int': 7176} |
| `processes` | {'int': 7176} |
| `pssFallbackProcesses` | {'int': 7176} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7176} |
| `boundedLogPssKb` | {'int': 7176} |
| `boxNodeOtherPssKb` | {'int': 7176} |
| `cookiePersistPssKb` | {'int': 7176} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7176} |
| `execDaemonWindowProcesses` | {'int': 7176} |
| `execDaemonWindowPssKb` | {'int': 7176} |
| `kind` | {'str': 7176} |
| `playwrightServerPssKb` | {'int': 7176} |
| `playwrightWorkerPssKb` | {'int': 7176} |
| `sandHostPssKb` | {'int': 7176} |
| `sessionSyncPssKb` | {'int': 7176} |
| `supervisorPssKb` | {'int': 7176} |
| `uaGovernorPssKb` | {'int': 7176} |
| `unrecognizedNodeProcesses` | {'int': 7176} |
| `unrecognizedNodePssKb` | {'int': 7176} |
| `webBotAuthPssKb` | {'int': 7176} |
| `windowRouterPssKb` | {'int': 7176} |
| `xfcePanelPssKb` | {'int': 7176} |
| `xvfbPssKb` | {'int': 7176} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1584} |
| `kind` | {'str': 1584} |
| `source` | {'str': 1584} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7176 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
