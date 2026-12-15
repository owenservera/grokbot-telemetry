# sandbox_telemetry_parse — 2026-12-15 18:54:26 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2865093 lines=6284
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2794 |
| `process_role_sample` | 2794 |
| `store_fuse_start` | 686 |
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
| `chromeBrowserPssKb` | {'int': 2794} |
| `chromeGpuPssKb` | {'int': 2794} |
| `chromeOtherPssKb` | {'int': 2794} |
| `chromeProcesses` | {'int': 2794} |
| `chromeProfiles` | {'int': 2794} |
| `chromeRendererMaxPssKb` | {'int': 2794} |
| `chromeRendererPssKb` | {'int': 2794} |
| `chromeRenderers` | {'int': 2794} |
| `chromeTabs` | {'int': 2794} |
| `chromeTabsProbedProfiles` | {'int': 2794} |
| `chromeUtilityPssKb` | {'int': 2794} |
| `desktopPssKb` | {'int': 2794} |
| `hostPssKb` | {'int': 2794} |
| `kind` | {'str': 2794} |
| `memAvailableKb` | {'int': 2794} |
| `memTotalKb` | {'int': 2794} |
| `otherPssKb` | {'int': 2794} |
| `processes` | {'int': 2794} |
| `pssFallbackProcesses` | {'int': 2794} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2794} |
| `boundedLogPssKb` | {'int': 2794} |
| `boxNodeOtherPssKb` | {'int': 2794} |
| `cookiePersistPssKb` | {'int': 2794} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2794} |
| `execDaemonWindowProcesses` | {'int': 2794} |
| `execDaemonWindowPssKb` | {'int': 2794} |
| `kind` | {'str': 2794} |
| `playwrightServerPssKb` | {'int': 2794} |
| `playwrightWorkerPssKb` | {'int': 2794} |
| `sandHostPssKb` | {'int': 2794} |
| `sessionSyncPssKb` | {'int': 2794} |
| `supervisorPssKb` | {'int': 2794} |
| `uaGovernorPssKb` | {'int': 2794} |
| `unrecognizedNodeProcesses` | {'int': 2794} |
| `unrecognizedNodePssKb` | {'int': 2794} |
| `webBotAuthPssKb` | {'int': 2794} |
| `windowRouterPssKb` | {'int': 2794} |
| `xfcePanelPssKb` | {'int': 2794} |
| `xvfbPssKb` | {'int': 2794} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 686} |
| `kind` | {'str': 686} |
| `source` | {'str': 686} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2794 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
