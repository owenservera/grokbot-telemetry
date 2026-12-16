# sandbox_telemetry_parse — 2026-12-16 22:53:11 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4101566 lines=8932
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3999 |
| `process_role_sample` | 3999 |
| `store_fuse_start` | 924 |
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
| `chromeBrowserPssKb` | {'int': 3999} |
| `chromeGpuPssKb` | {'int': 3999} |
| `chromeOtherPssKb` | {'int': 3999} |
| `chromeProcesses` | {'int': 3999} |
| `chromeProfiles` | {'int': 3999} |
| `chromeRendererMaxPssKb` | {'int': 3999} |
| `chromeRendererPssKb` | {'int': 3999} |
| `chromeRenderers` | {'int': 3999} |
| `chromeTabs` | {'int': 3999} |
| `chromeTabsProbedProfiles` | {'int': 3999} |
| `chromeUtilityPssKb` | {'int': 3999} |
| `desktopPssKb` | {'int': 3999} |
| `hostPssKb` | {'int': 3999} |
| `kind` | {'str': 3999} |
| `memAvailableKb` | {'int': 3999} |
| `memTotalKb` | {'int': 3999} |
| `otherPssKb` | {'int': 3999} |
| `processes` | {'int': 3999} |
| `pssFallbackProcesses` | {'int': 3999} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3999} |
| `boundedLogPssKb` | {'int': 3999} |
| `boxNodeOtherPssKb` | {'int': 3999} |
| `cookiePersistPssKb` | {'int': 3999} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3999} |
| `execDaemonWindowProcesses` | {'int': 3999} |
| `execDaemonWindowPssKb` | {'int': 3999} |
| `kind` | {'str': 3999} |
| `playwrightServerPssKb` | {'int': 3999} |
| `playwrightWorkerPssKb` | {'int': 3999} |
| `sandHostPssKb` | {'int': 3999} |
| `sessionSyncPssKb` | {'int': 3999} |
| `supervisorPssKb` | {'int': 3999} |
| `uaGovernorPssKb` | {'int': 3999} |
| `unrecognizedNodeProcesses` | {'int': 3999} |
| `unrecognizedNodePssKb` | {'int': 3999} |
| `webBotAuthPssKb` | {'int': 3999} |
| `windowRouterPssKb` | {'int': 3999} |
| `xfcePanelPssKb` | {'int': 3999} |
| `xvfbPssKb` | {'int': 3999} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 924} |
| `kind` | {'str': 924} |
| `source` | {'str': 924} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3999 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
