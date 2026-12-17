# sandbox_telemetry_parse — 2026-12-17 19:31:57 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5055689 lines=10976
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4929 |
| `process_role_sample` | 4929 |
| `store_fuse_start` | 1108 |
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
| `chromeBrowserPssKb` | {'int': 4929} |
| `chromeGpuPssKb` | {'int': 4929} |
| `chromeOtherPssKb` | {'int': 4929} |
| `chromeProcesses` | {'int': 4929} |
| `chromeProfiles` | {'int': 4929} |
| `chromeRendererMaxPssKb` | {'int': 4929} |
| `chromeRendererPssKb` | {'int': 4929} |
| `chromeRenderers` | {'int': 4929} |
| `chromeTabs` | {'int': 4929} |
| `chromeTabsProbedProfiles` | {'int': 4929} |
| `chromeUtilityPssKb` | {'int': 4929} |
| `desktopPssKb` | {'int': 4929} |
| `hostPssKb` | {'int': 4929} |
| `kind` | {'str': 4929} |
| `memAvailableKb` | {'int': 4929} |
| `memTotalKb` | {'int': 4929} |
| `otherPssKb` | {'int': 4929} |
| `processes` | {'int': 4929} |
| `pssFallbackProcesses` | {'int': 4929} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4929} |
| `boundedLogPssKb` | {'int': 4929} |
| `boxNodeOtherPssKb` | {'int': 4929} |
| `cookiePersistPssKb` | {'int': 4929} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4929} |
| `execDaemonWindowProcesses` | {'int': 4929} |
| `execDaemonWindowPssKb` | {'int': 4929} |
| `kind` | {'str': 4929} |
| `playwrightServerPssKb` | {'int': 4929} |
| `playwrightWorkerPssKb` | {'int': 4929} |
| `sandHostPssKb` | {'int': 4929} |
| `sessionSyncPssKb` | {'int': 4929} |
| `supervisorPssKb` | {'int': 4929} |
| `uaGovernorPssKb` | {'int': 4929} |
| `unrecognizedNodeProcesses` | {'int': 4929} |
| `unrecognizedNodePssKb` | {'int': 4929} |
| `webBotAuthPssKb` | {'int': 4929} |
| `windowRouterPssKb` | {'int': 4929} |
| `xfcePanelPssKb` | {'int': 4929} |
| `xvfbPssKb` | {'int': 4929} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1108} |
| `kind` | {'str': 1108} |
| `source` | {'str': 1108} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4929 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
