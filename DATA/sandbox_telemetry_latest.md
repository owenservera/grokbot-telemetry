# sandbox_telemetry_parse — 2026-12-16 16:01:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3786965 lines=8263
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3692 |
| `process_role_sample` | 3692 |
| `store_fuse_start` | 869 |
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
| `chromeBrowserPssKb` | {'int': 3692} |
| `chromeGpuPssKb` | {'int': 3692} |
| `chromeOtherPssKb` | {'int': 3692} |
| `chromeProcesses` | {'int': 3692} |
| `chromeProfiles` | {'int': 3692} |
| `chromeRendererMaxPssKb` | {'int': 3692} |
| `chromeRendererPssKb` | {'int': 3692} |
| `chromeRenderers` | {'int': 3692} |
| `chromeTabs` | {'int': 3692} |
| `chromeTabsProbedProfiles` | {'int': 3692} |
| `chromeUtilityPssKb` | {'int': 3692} |
| `desktopPssKb` | {'int': 3692} |
| `hostPssKb` | {'int': 3692} |
| `kind` | {'str': 3692} |
| `memAvailableKb` | {'int': 3692} |
| `memTotalKb` | {'int': 3692} |
| `otherPssKb` | {'int': 3692} |
| `processes` | {'int': 3692} |
| `pssFallbackProcesses` | {'int': 3692} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3692} |
| `boundedLogPssKb` | {'int': 3692} |
| `boxNodeOtherPssKb` | {'int': 3692} |
| `cookiePersistPssKb` | {'int': 3692} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3692} |
| `execDaemonWindowProcesses` | {'int': 3692} |
| `execDaemonWindowPssKb` | {'int': 3692} |
| `kind` | {'str': 3692} |
| `playwrightServerPssKb` | {'int': 3692} |
| `playwrightWorkerPssKb` | {'int': 3692} |
| `sandHostPssKb` | {'int': 3692} |
| `sessionSyncPssKb` | {'int': 3692} |
| `supervisorPssKb` | {'int': 3692} |
| `uaGovernorPssKb` | {'int': 3692} |
| `unrecognizedNodeProcesses` | {'int': 3692} |
| `unrecognizedNodePssKb` | {'int': 3692} |
| `webBotAuthPssKb` | {'int': 3692} |
| `windowRouterPssKb` | {'int': 3692} |
| `xfcePanelPssKb` | {'int': 3692} |
| `xvfbPssKb` | {'int': 3692} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 869} |
| `kind` | {'str': 869} |
| `source` | {'str': 869} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3692 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
