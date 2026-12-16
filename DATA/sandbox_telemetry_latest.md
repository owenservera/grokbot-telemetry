# sandbox_telemetry_parse — 2026-12-16 17:39:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3869420 lines=8432
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3773 |
| `process_role_sample` | 3773 |
| `store_fuse_start` | 876 |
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
| `chromeBrowserPssKb` | {'int': 3773} |
| `chromeGpuPssKb` | {'int': 3773} |
| `chromeOtherPssKb` | {'int': 3773} |
| `chromeProcesses` | {'int': 3773} |
| `chromeProfiles` | {'int': 3773} |
| `chromeRendererMaxPssKb` | {'int': 3773} |
| `chromeRendererPssKb` | {'int': 3773} |
| `chromeRenderers` | {'int': 3773} |
| `chromeTabs` | {'int': 3773} |
| `chromeTabsProbedProfiles` | {'int': 3773} |
| `chromeUtilityPssKb` | {'int': 3773} |
| `desktopPssKb` | {'int': 3773} |
| `hostPssKb` | {'int': 3773} |
| `kind` | {'str': 3773} |
| `memAvailableKb` | {'int': 3773} |
| `memTotalKb` | {'int': 3773} |
| `otherPssKb` | {'int': 3773} |
| `processes` | {'int': 3773} |
| `pssFallbackProcesses` | {'int': 3773} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3773} |
| `boundedLogPssKb` | {'int': 3773} |
| `boxNodeOtherPssKb` | {'int': 3773} |
| `cookiePersistPssKb` | {'int': 3773} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3773} |
| `execDaemonWindowProcesses` | {'int': 3773} |
| `execDaemonWindowPssKb` | {'int': 3773} |
| `kind` | {'str': 3773} |
| `playwrightServerPssKb` | {'int': 3773} |
| `playwrightWorkerPssKb` | {'int': 3773} |
| `sandHostPssKb` | {'int': 3773} |
| `sessionSyncPssKb` | {'int': 3773} |
| `supervisorPssKb` | {'int': 3773} |
| `uaGovernorPssKb` | {'int': 3773} |
| `unrecognizedNodeProcesses` | {'int': 3773} |
| `unrecognizedNodePssKb` | {'int': 3773} |
| `webBotAuthPssKb` | {'int': 3773} |
| `windowRouterPssKb` | {'int': 3773} |
| `xfcePanelPssKb` | {'int': 3773} |
| `xvfbPssKb` | {'int': 3773} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 876} |
| `kind` | {'str': 876} |
| `source` | {'str': 876} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3773 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
