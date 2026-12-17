# sandbox_telemetry_parse — 2026-12-18 00:28:14 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5273428 lines=11446
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5141 |
| `process_role_sample` | 5141 |
| `store_fuse_start` | 1154 |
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
| `chromeBrowserPssKb` | {'int': 5141} |
| `chromeGpuPssKb` | {'int': 5141} |
| `chromeOtherPssKb` | {'int': 5141} |
| `chromeProcesses` | {'int': 5141} |
| `chromeProfiles` | {'int': 5141} |
| `chromeRendererMaxPssKb` | {'int': 5141} |
| `chromeRendererPssKb` | {'int': 5141} |
| `chromeRenderers` | {'int': 5141} |
| `chromeTabs` | {'int': 5141} |
| `chromeTabsProbedProfiles` | {'int': 5141} |
| `chromeUtilityPssKb` | {'int': 5141} |
| `desktopPssKb` | {'int': 5141} |
| `hostPssKb` | {'int': 5141} |
| `kind` | {'str': 5141} |
| `memAvailableKb` | {'int': 5141} |
| `memTotalKb` | {'int': 5141} |
| `otherPssKb` | {'int': 5141} |
| `processes` | {'int': 5141} |
| `pssFallbackProcesses` | {'int': 5141} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5141} |
| `boundedLogPssKb` | {'int': 5141} |
| `boxNodeOtherPssKb` | {'int': 5141} |
| `cookiePersistPssKb` | {'int': 5141} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5141} |
| `execDaemonWindowProcesses` | {'int': 5141} |
| `execDaemonWindowPssKb` | {'int': 5141} |
| `kind` | {'str': 5141} |
| `playwrightServerPssKb` | {'int': 5141} |
| `playwrightWorkerPssKb` | {'int': 5141} |
| `sandHostPssKb` | {'int': 5141} |
| `sessionSyncPssKb` | {'int': 5141} |
| `supervisorPssKb` | {'int': 5141} |
| `uaGovernorPssKb` | {'int': 5141} |
| `unrecognizedNodeProcesses` | {'int': 5141} |
| `unrecognizedNodePssKb` | {'int': 5141} |
| `webBotAuthPssKb` | {'int': 5141} |
| `windowRouterPssKb` | {'int': 5141} |
| `xfcePanelPssKb` | {'int': 5141} |
| `xvfbPssKb` | {'int': 5141} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1154} |
| `kind` | {'str': 1154} |
| `source` | {'str': 1154} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5141 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
