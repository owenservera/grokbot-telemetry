# sandbox_telemetry_parse — 2026-12-16 13:28:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3662171 lines=8000
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3570 |
| `process_role_sample` | 3570 |
| `store_fuse_start` | 850 |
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
| `chromeBrowserPssKb` | {'int': 3570} |
| `chromeGpuPssKb` | {'int': 3570} |
| `chromeOtherPssKb` | {'int': 3570} |
| `chromeProcesses` | {'int': 3570} |
| `chromeProfiles` | {'int': 3570} |
| `chromeRendererMaxPssKb` | {'int': 3570} |
| `chromeRendererPssKb` | {'int': 3570} |
| `chromeRenderers` | {'int': 3570} |
| `chromeTabs` | {'int': 3570} |
| `chromeTabsProbedProfiles` | {'int': 3570} |
| `chromeUtilityPssKb` | {'int': 3570} |
| `desktopPssKb` | {'int': 3570} |
| `hostPssKb` | {'int': 3570} |
| `kind` | {'str': 3570} |
| `memAvailableKb` | {'int': 3570} |
| `memTotalKb` | {'int': 3570} |
| `otherPssKb` | {'int': 3570} |
| `processes` | {'int': 3570} |
| `pssFallbackProcesses` | {'int': 3570} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3570} |
| `boundedLogPssKb` | {'int': 3570} |
| `boxNodeOtherPssKb` | {'int': 3570} |
| `cookiePersistPssKb` | {'int': 3570} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3570} |
| `execDaemonWindowProcesses` | {'int': 3570} |
| `execDaemonWindowPssKb` | {'int': 3570} |
| `kind` | {'str': 3570} |
| `playwrightServerPssKb` | {'int': 3570} |
| `playwrightWorkerPssKb` | {'int': 3570} |
| `sandHostPssKb` | {'int': 3570} |
| `sessionSyncPssKb` | {'int': 3570} |
| `supervisorPssKb` | {'int': 3570} |
| `uaGovernorPssKb` | {'int': 3570} |
| `unrecognizedNodeProcesses` | {'int': 3570} |
| `unrecognizedNodePssKb` | {'int': 3570} |
| `webBotAuthPssKb` | {'int': 3570} |
| `windowRouterPssKb` | {'int': 3570} |
| `xfcePanelPssKb` | {'int': 3570} |
| `xvfbPssKb` | {'int': 3570} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 850} |
| `kind` | {'str': 850} |
| `source` | {'str': 850} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3570 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
