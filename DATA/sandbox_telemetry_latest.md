# sandbox_telemetry_parse — 2026-12-16 04:42:28 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3293321 lines=7205
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3211 |
| `process_role_sample` | 3211 |
| `store_fuse_start` | 773 |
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
| `chromeBrowserPssKb` | {'int': 3211} |
| `chromeGpuPssKb` | {'int': 3211} |
| `chromeOtherPssKb` | {'int': 3211} |
| `chromeProcesses` | {'int': 3211} |
| `chromeProfiles` | {'int': 3211} |
| `chromeRendererMaxPssKb` | {'int': 3211} |
| `chromeRendererPssKb` | {'int': 3211} |
| `chromeRenderers` | {'int': 3211} |
| `chromeTabs` | {'int': 3211} |
| `chromeTabsProbedProfiles` | {'int': 3211} |
| `chromeUtilityPssKb` | {'int': 3211} |
| `desktopPssKb` | {'int': 3211} |
| `hostPssKb` | {'int': 3211} |
| `kind` | {'str': 3211} |
| `memAvailableKb` | {'int': 3211} |
| `memTotalKb` | {'int': 3211} |
| `otherPssKb` | {'int': 3211} |
| `processes` | {'int': 3211} |
| `pssFallbackProcesses` | {'int': 3211} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3211} |
| `boundedLogPssKb` | {'int': 3211} |
| `boxNodeOtherPssKb` | {'int': 3211} |
| `cookiePersistPssKb` | {'int': 3211} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3211} |
| `execDaemonWindowProcesses` | {'int': 3211} |
| `execDaemonWindowPssKb` | {'int': 3211} |
| `kind` | {'str': 3211} |
| `playwrightServerPssKb` | {'int': 3211} |
| `playwrightWorkerPssKb` | {'int': 3211} |
| `sandHostPssKb` | {'int': 3211} |
| `sessionSyncPssKb` | {'int': 3211} |
| `supervisorPssKb` | {'int': 3211} |
| `uaGovernorPssKb` | {'int': 3211} |
| `unrecognizedNodeProcesses` | {'int': 3211} |
| `unrecognizedNodePssKb` | {'int': 3211} |
| `webBotAuthPssKb` | {'int': 3211} |
| `windowRouterPssKb` | {'int': 3211} |
| `xfcePanelPssKb` | {'int': 3211} |
| `xvfbPssKb` | {'int': 3211} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 773} |
| `kind` | {'str': 773} |
| `source` | {'str': 773} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3211 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
