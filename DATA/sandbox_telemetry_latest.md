# sandbox_telemetry_parse — 2026-12-15 13:16:04 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2619228 lines=5749
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2555 |
| `process_role_sample` | 2555 |
| `store_fuse_start` | 631 |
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
| `chromeBrowserPssKb` | {'int': 2555} |
| `chromeGpuPssKb` | {'int': 2555} |
| `chromeOtherPssKb` | {'int': 2555} |
| `chromeProcesses` | {'int': 2555} |
| `chromeProfiles` | {'int': 2555} |
| `chromeRendererMaxPssKb` | {'int': 2555} |
| `chromeRendererPssKb` | {'int': 2555} |
| `chromeRenderers` | {'int': 2555} |
| `chromeTabs` | {'int': 2555} |
| `chromeTabsProbedProfiles` | {'int': 2555} |
| `chromeUtilityPssKb` | {'int': 2555} |
| `desktopPssKb` | {'int': 2555} |
| `hostPssKb` | {'int': 2555} |
| `kind` | {'str': 2555} |
| `memAvailableKb` | {'int': 2555} |
| `memTotalKb` | {'int': 2555} |
| `otherPssKb` | {'int': 2555} |
| `processes` | {'int': 2555} |
| `pssFallbackProcesses` | {'int': 2555} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2555} |
| `boundedLogPssKb` | {'int': 2555} |
| `boxNodeOtherPssKb` | {'int': 2555} |
| `cookiePersistPssKb` | {'int': 2555} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2555} |
| `execDaemonWindowProcesses` | {'int': 2555} |
| `execDaemonWindowPssKb` | {'int': 2555} |
| `kind` | {'str': 2555} |
| `playwrightServerPssKb` | {'int': 2555} |
| `playwrightWorkerPssKb` | {'int': 2555} |
| `sandHostPssKb` | {'int': 2555} |
| `sessionSyncPssKb` | {'int': 2555} |
| `supervisorPssKb` | {'int': 2555} |
| `uaGovernorPssKb` | {'int': 2555} |
| `unrecognizedNodeProcesses` | {'int': 2555} |
| `unrecognizedNodePssKb` | {'int': 2555} |
| `webBotAuthPssKb` | {'int': 2555} |
| `windowRouterPssKb` | {'int': 2555} |
| `xfcePanelPssKb` | {'int': 2555} |
| `xvfbPssKb` | {'int': 2555} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 631} |
| `kind` | {'str': 631} |
| `source` | {'str': 631} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2555 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
