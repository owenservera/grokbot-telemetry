# sandbox_telemetry_parse — 2026-12-21 23:26:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7021970 lines=15224
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6852 |
| `process_role_sample` | 6852 |
| `store_fuse_start` | 1508 |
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
| `chromeBrowserPssKb` | {'int': 6852} |
| `chromeGpuPssKb` | {'int': 6852} |
| `chromeOtherPssKb` | {'int': 6852} |
| `chromeProcesses` | {'int': 6852} |
| `chromeProfiles` | {'int': 6852} |
| `chromeRendererMaxPssKb` | {'int': 6852} |
| `chromeRendererPssKb` | {'int': 6852} |
| `chromeRenderers` | {'int': 6852} |
| `chromeTabs` | {'int': 6852} |
| `chromeTabsProbedProfiles` | {'int': 6852} |
| `chromeUtilityPssKb` | {'int': 6852} |
| `desktopPssKb` | {'int': 6852} |
| `hostPssKb` | {'int': 6852} |
| `kind` | {'str': 6852} |
| `memAvailableKb` | {'int': 6852} |
| `memTotalKb` | {'int': 6852} |
| `otherPssKb` | {'int': 6852} |
| `processes` | {'int': 6852} |
| `pssFallbackProcesses` | {'int': 6852} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6852} |
| `boundedLogPssKb` | {'int': 6852} |
| `boxNodeOtherPssKb` | {'int': 6852} |
| `cookiePersistPssKb` | {'int': 6852} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6852} |
| `execDaemonWindowProcesses` | {'int': 6852} |
| `execDaemonWindowPssKb` | {'int': 6852} |
| `kind` | {'str': 6852} |
| `playwrightServerPssKb` | {'int': 6852} |
| `playwrightWorkerPssKb` | {'int': 6852} |
| `sandHostPssKb` | {'int': 6852} |
| `sessionSyncPssKb` | {'int': 6852} |
| `supervisorPssKb` | {'int': 6852} |
| `uaGovernorPssKb` | {'int': 6852} |
| `unrecognizedNodeProcesses` | {'int': 6852} |
| `unrecognizedNodePssKb` | {'int': 6852} |
| `webBotAuthPssKb` | {'int': 6852} |
| `windowRouterPssKb` | {'int': 6852} |
| `xfcePanelPssKb` | {'int': 6852} |
| `xvfbPssKb` | {'int': 6852} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1508} |
| `kind` | {'str': 1508} |
| `source` | {'str': 1508} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6852 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
