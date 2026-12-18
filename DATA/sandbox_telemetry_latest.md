# sandbox_telemetry_parse — 2026-12-18 03:31:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5405260 lines=11729
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5270 |
| `process_role_sample` | 5270 |
| `store_fuse_start` | 1179 |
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
| `chromeBrowserPssKb` | {'int': 5270} |
| `chromeGpuPssKb` | {'int': 5270} |
| `chromeOtherPssKb` | {'int': 5270} |
| `chromeProcesses` | {'int': 5270} |
| `chromeProfiles` | {'int': 5270} |
| `chromeRendererMaxPssKb` | {'int': 5270} |
| `chromeRendererPssKb` | {'int': 5270} |
| `chromeRenderers` | {'int': 5270} |
| `chromeTabs` | {'int': 5270} |
| `chromeTabsProbedProfiles` | {'int': 5270} |
| `chromeUtilityPssKb` | {'int': 5270} |
| `desktopPssKb` | {'int': 5270} |
| `hostPssKb` | {'int': 5270} |
| `kind` | {'str': 5270} |
| `memAvailableKb` | {'int': 5270} |
| `memTotalKb` | {'int': 5270} |
| `otherPssKb` | {'int': 5270} |
| `processes` | {'int': 5270} |
| `pssFallbackProcesses` | {'int': 5270} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5270} |
| `boundedLogPssKb` | {'int': 5270} |
| `boxNodeOtherPssKb` | {'int': 5270} |
| `cookiePersistPssKb` | {'int': 5270} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5270} |
| `execDaemonWindowProcesses` | {'int': 5270} |
| `execDaemonWindowPssKb` | {'int': 5270} |
| `kind` | {'str': 5270} |
| `playwrightServerPssKb` | {'int': 5270} |
| `playwrightWorkerPssKb` | {'int': 5270} |
| `sandHostPssKb` | {'int': 5270} |
| `sessionSyncPssKb` | {'int': 5270} |
| `supervisorPssKb` | {'int': 5270} |
| `uaGovernorPssKb` | {'int': 5270} |
| `unrecognizedNodeProcesses` | {'int': 5270} |
| `unrecognizedNodePssKb` | {'int': 5270} |
| `webBotAuthPssKb` | {'int': 5270} |
| `windowRouterPssKb` | {'int': 5270} |
| `xfcePanelPssKb` | {'int': 5270} |
| `xvfbPssKb` | {'int': 5270} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1179} |
| `kind` | {'str': 1179} |
| `source` | {'str': 1179} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5270 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
