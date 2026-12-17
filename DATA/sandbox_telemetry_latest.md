# sandbox_telemetry_parse — 2026-12-17 08:22:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4546864 lines=9886
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4433 |
| `process_role_sample` | 4433 |
| `store_fuse_start` | 1010 |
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
| `chromeBrowserPssKb` | {'int': 4433} |
| `chromeGpuPssKb` | {'int': 4433} |
| `chromeOtherPssKb` | {'int': 4433} |
| `chromeProcesses` | {'int': 4433} |
| `chromeProfiles` | {'int': 4433} |
| `chromeRendererMaxPssKb` | {'int': 4433} |
| `chromeRendererPssKb` | {'int': 4433} |
| `chromeRenderers` | {'int': 4433} |
| `chromeTabs` | {'int': 4433} |
| `chromeTabsProbedProfiles` | {'int': 4433} |
| `chromeUtilityPssKb` | {'int': 4433} |
| `desktopPssKb` | {'int': 4433} |
| `hostPssKb` | {'int': 4433} |
| `kind` | {'str': 4433} |
| `memAvailableKb` | {'int': 4433} |
| `memTotalKb` | {'int': 4433} |
| `otherPssKb` | {'int': 4433} |
| `processes` | {'int': 4433} |
| `pssFallbackProcesses` | {'int': 4433} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4433} |
| `boundedLogPssKb` | {'int': 4433} |
| `boxNodeOtherPssKb` | {'int': 4433} |
| `cookiePersistPssKb` | {'int': 4433} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4433} |
| `execDaemonWindowProcesses` | {'int': 4433} |
| `execDaemonWindowPssKb` | {'int': 4433} |
| `kind` | {'str': 4433} |
| `playwrightServerPssKb` | {'int': 4433} |
| `playwrightWorkerPssKb` | {'int': 4433} |
| `sandHostPssKb` | {'int': 4433} |
| `sessionSyncPssKb` | {'int': 4433} |
| `supervisorPssKb` | {'int': 4433} |
| `uaGovernorPssKb` | {'int': 4433} |
| `unrecognizedNodeProcesses` | {'int': 4433} |
| `unrecognizedNodePssKb` | {'int': 4433} |
| `webBotAuthPssKb` | {'int': 4433} |
| `windowRouterPssKb` | {'int': 4433} |
| `xfcePanelPssKb` | {'int': 4433} |
| `xvfbPssKb` | {'int': 4433} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1010} |
| `kind` | {'str': 1010} |
| `source` | {'str': 1010} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4433 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
