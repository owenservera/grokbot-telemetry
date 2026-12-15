# sandbox_telemetry_parse — 2026-12-15 02:51:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2174780 lines=4778
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2123 |
| `process_role_sample` | 2123 |
| `store_fuse_start` | 524 |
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
| `chromeBrowserPssKb` | {'int': 2123} |
| `chromeGpuPssKb` | {'int': 2123} |
| `chromeOtherPssKb` | {'int': 2123} |
| `chromeProcesses` | {'int': 2123} |
| `chromeProfiles` | {'int': 2123} |
| `chromeRendererMaxPssKb` | {'int': 2123} |
| `chromeRendererPssKb` | {'int': 2123} |
| `chromeRenderers` | {'int': 2123} |
| `chromeTabs` | {'int': 2123} |
| `chromeTabsProbedProfiles` | {'int': 2123} |
| `chromeUtilityPssKb` | {'int': 2123} |
| `desktopPssKb` | {'int': 2123} |
| `hostPssKb` | {'int': 2123} |
| `kind` | {'str': 2123} |
| `memAvailableKb` | {'int': 2123} |
| `memTotalKb` | {'int': 2123} |
| `otherPssKb` | {'int': 2123} |
| `processes` | {'int': 2123} |
| `pssFallbackProcesses` | {'int': 2123} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2123} |
| `boundedLogPssKb` | {'int': 2123} |
| `boxNodeOtherPssKb` | {'int': 2123} |
| `cookiePersistPssKb` | {'int': 2123} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2123} |
| `execDaemonWindowProcesses` | {'int': 2123} |
| `execDaemonWindowPssKb` | {'int': 2123} |
| `kind` | {'str': 2123} |
| `playwrightServerPssKb` | {'int': 2123} |
| `playwrightWorkerPssKb` | {'int': 2123} |
| `sandHostPssKb` | {'int': 2123} |
| `sessionSyncPssKb` | {'int': 2123} |
| `supervisorPssKb` | {'int': 2123} |
| `uaGovernorPssKb` | {'int': 2123} |
| `unrecognizedNodeProcesses` | {'int': 2123} |
| `unrecognizedNodePssKb` | {'int': 2123} |
| `webBotAuthPssKb` | {'int': 2123} |
| `windowRouterPssKb` | {'int': 2123} |
| `xfcePanelPssKb` | {'int': 2123} |
| `xvfbPssKb` | {'int': 2123} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 524} |
| `kind` | {'str': 524} |
| `source` | {'str': 524} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2123 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
