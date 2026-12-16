# sandbox_telemetry_parse — 2026-12-16 09:13:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3486685 lines=7624
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3399 |
| `process_role_sample` | 3399 |
| `store_fuse_start` | 816 |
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
| `chromeBrowserPssKb` | {'int': 3399} |
| `chromeGpuPssKb` | {'int': 3399} |
| `chromeOtherPssKb` | {'int': 3399} |
| `chromeProcesses` | {'int': 3399} |
| `chromeProfiles` | {'int': 3399} |
| `chromeRendererMaxPssKb` | {'int': 3399} |
| `chromeRendererPssKb` | {'int': 3399} |
| `chromeRenderers` | {'int': 3399} |
| `chromeTabs` | {'int': 3399} |
| `chromeTabsProbedProfiles` | {'int': 3399} |
| `chromeUtilityPssKb` | {'int': 3399} |
| `desktopPssKb` | {'int': 3399} |
| `hostPssKb` | {'int': 3399} |
| `kind` | {'str': 3399} |
| `memAvailableKb` | {'int': 3399} |
| `memTotalKb` | {'int': 3399} |
| `otherPssKb` | {'int': 3399} |
| `processes` | {'int': 3399} |
| `pssFallbackProcesses` | {'int': 3399} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3399} |
| `boundedLogPssKb` | {'int': 3399} |
| `boxNodeOtherPssKb` | {'int': 3399} |
| `cookiePersistPssKb` | {'int': 3399} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3399} |
| `execDaemonWindowProcesses` | {'int': 3399} |
| `execDaemonWindowPssKb` | {'int': 3399} |
| `kind` | {'str': 3399} |
| `playwrightServerPssKb` | {'int': 3399} |
| `playwrightWorkerPssKb` | {'int': 3399} |
| `sandHostPssKb` | {'int': 3399} |
| `sessionSyncPssKb` | {'int': 3399} |
| `supervisorPssKb` | {'int': 3399} |
| `uaGovernorPssKb` | {'int': 3399} |
| `unrecognizedNodeProcesses` | {'int': 3399} |
| `unrecognizedNodePssKb` | {'int': 3399} |
| `webBotAuthPssKb` | {'int': 3399} |
| `windowRouterPssKb` | {'int': 3399} |
| `xfcePanelPssKb` | {'int': 3399} |
| `xvfbPssKb` | {'int': 3399} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 816} |
| `kind` | {'str': 816} |
| `source` | {'str': 816} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3399 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
