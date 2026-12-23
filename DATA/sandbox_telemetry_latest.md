# sandbox_telemetry_parse — 2026-12-23 05:26:09 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=8249672 lines=17894
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 8047 |
| `process_role_sample` | 8047 |
| `store_fuse_start` | 1788 |
| `egress_tunnel` | 7 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 8047} |
| `chromeGpuPssKb` | {'int': 8047} |
| `chromeOtherPssKb` | {'int': 8047} |
| `chromeProcesses` | {'int': 8047} |
| `chromeProfiles` | {'int': 8047} |
| `chromeRendererMaxPssKb` | {'int': 8047} |
| `chromeRendererPssKb` | {'int': 8047} |
| `chromeRenderers` | {'int': 8047} |
| `chromeTabs` | {'int': 8047} |
| `chromeTabsProbedProfiles` | {'int': 8047} |
| `chromeUtilityPssKb` | {'int': 8047} |
| `desktopPssKb` | {'int': 8047} |
| `hostPssKb` | {'int': 8047} |
| `kind` | {'str': 8047} |
| `memAvailableKb` | {'int': 8047} |
| `memTotalKb` | {'int': 8047} |
| `otherPssKb` | {'int': 8047} |
| `processes` | {'int': 8047} |
| `pssFallbackProcesses` | {'int': 8047} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 8047} |
| `boundedLogPssKb` | {'int': 8047} |
| `boxNodeOtherPssKb` | {'int': 8047} |
| `cookiePersistPssKb` | {'int': 8047} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 8047} |
| `execDaemonWindowProcesses` | {'int': 8047} |
| `execDaemonWindowPssKb` | {'int': 8047} |
| `kind` | {'str': 8047} |
| `playwrightServerPssKb` | {'int': 8047} |
| `playwrightWorkerPssKb` | {'int': 8047} |
| `sandHostPssKb` | {'int': 8047} |
| `sessionSyncPssKb` | {'int': 8047} |
| `supervisorPssKb` | {'int': 8047} |
| `uaGovernorPssKb` | {'int': 8047} |
| `unrecognizedNodeProcesses` | {'int': 8047} |
| `unrecognizedNodePssKb` | {'int': 8047} |
| `webBotAuthPssKb` | {'int': 8047} |
| `windowRouterPssKb` | {'int': 8047} |
| `xfcePanelPssKb` | {'int': 8047} |
| `xvfbPssKb` | {'int': 8047} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1788} |
| `kind` | {'str': 1788} |
| `source` | {'str': 1788} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=8047 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
