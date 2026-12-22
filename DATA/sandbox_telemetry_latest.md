# sandbox_telemetry_parse — 2026-12-22 13:10:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=7583301 lines=16450
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 7399 |
| `process_role_sample` | 7399 |
| `store_fuse_start` | 1640 |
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
| `chromeBrowserPssKb` | {'int': 7399} |
| `chromeGpuPssKb` | {'int': 7399} |
| `chromeOtherPssKb` | {'int': 7399} |
| `chromeProcesses` | {'int': 7399} |
| `chromeProfiles` | {'int': 7399} |
| `chromeRendererMaxPssKb` | {'int': 7399} |
| `chromeRendererPssKb` | {'int': 7399} |
| `chromeRenderers` | {'int': 7399} |
| `chromeTabs` | {'int': 7399} |
| `chromeTabsProbedProfiles` | {'int': 7399} |
| `chromeUtilityPssKb` | {'int': 7399} |
| `desktopPssKb` | {'int': 7399} |
| `hostPssKb` | {'int': 7399} |
| `kind` | {'str': 7399} |
| `memAvailableKb` | {'int': 7399} |
| `memTotalKb` | {'int': 7399} |
| `otherPssKb` | {'int': 7399} |
| `processes` | {'int': 7399} |
| `pssFallbackProcesses` | {'int': 7399} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 7399} |
| `boundedLogPssKb` | {'int': 7399} |
| `boxNodeOtherPssKb` | {'int': 7399} |
| `cookiePersistPssKb` | {'int': 7399} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 7399} |
| `execDaemonWindowProcesses` | {'int': 7399} |
| `execDaemonWindowPssKb` | {'int': 7399} |
| `kind` | {'str': 7399} |
| `playwrightServerPssKb` | {'int': 7399} |
| `playwrightWorkerPssKb` | {'int': 7399} |
| `sandHostPssKb` | {'int': 7399} |
| `sessionSyncPssKb` | {'int': 7399} |
| `supervisorPssKb` | {'int': 7399} |
| `uaGovernorPssKb` | {'int': 7399} |
| `unrecognizedNodeProcesses` | {'int': 7399} |
| `unrecognizedNodePssKb` | {'int': 7399} |
| `webBotAuthPssKb` | {'int': 7399} |
| `windowRouterPssKb` | {'int': 7399} |
| `xfcePanelPssKb` | {'int': 7399} |
| `xvfbPssKb` | {'int': 7399} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1640} |
| `kind` | {'str': 1640} |
| `source` | {'str': 1640} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=7399 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
