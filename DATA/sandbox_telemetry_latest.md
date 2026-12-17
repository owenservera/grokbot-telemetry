# sandbox_telemetry_parse — 2026-12-17 01:02:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4211912 lines=9163
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4107 |
| `process_role_sample` | 4107 |
| `store_fuse_start` | 939 |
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
| `chromeBrowserPssKb` | {'int': 4107} |
| `chromeGpuPssKb` | {'int': 4107} |
| `chromeOtherPssKb` | {'int': 4107} |
| `chromeProcesses` | {'int': 4107} |
| `chromeProfiles` | {'int': 4107} |
| `chromeRendererMaxPssKb` | {'int': 4107} |
| `chromeRendererPssKb` | {'int': 4107} |
| `chromeRenderers` | {'int': 4107} |
| `chromeTabs` | {'int': 4107} |
| `chromeTabsProbedProfiles` | {'int': 4107} |
| `chromeUtilityPssKb` | {'int': 4107} |
| `desktopPssKb` | {'int': 4107} |
| `hostPssKb` | {'int': 4107} |
| `kind` | {'str': 4107} |
| `memAvailableKb` | {'int': 4107} |
| `memTotalKb` | {'int': 4107} |
| `otherPssKb` | {'int': 4107} |
| `processes` | {'int': 4107} |
| `pssFallbackProcesses` | {'int': 4107} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4107} |
| `boundedLogPssKb` | {'int': 4107} |
| `boxNodeOtherPssKb` | {'int': 4107} |
| `cookiePersistPssKb` | {'int': 4107} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4107} |
| `execDaemonWindowProcesses` | {'int': 4107} |
| `execDaemonWindowPssKb` | {'int': 4107} |
| `kind` | {'str': 4107} |
| `playwrightServerPssKb` | {'int': 4107} |
| `playwrightWorkerPssKb` | {'int': 4107} |
| `sandHostPssKb` | {'int': 4107} |
| `sessionSyncPssKb` | {'int': 4107} |
| `supervisorPssKb` | {'int': 4107} |
| `uaGovernorPssKb` | {'int': 4107} |
| `unrecognizedNodeProcesses` | {'int': 4107} |
| `unrecognizedNodePssKb` | {'int': 4107} |
| `webBotAuthPssKb` | {'int': 4107} |
| `windowRouterPssKb` | {'int': 4107} |
| `xfcePanelPssKb` | {'int': 4107} |
| `xvfbPssKb` | {'int': 4107} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 939} |
| `kind` | {'str': 939} |
| `source` | {'str': 939} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4107 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
