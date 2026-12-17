# sandbox_telemetry_parse — 2026-12-17 04:51:31 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4375604 lines=9520
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4266 |
| `process_role_sample` | 4266 |
| `store_fuse_start` | 978 |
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
| `chromeBrowserPssKb` | {'int': 4266} |
| `chromeGpuPssKb` | {'int': 4266} |
| `chromeOtherPssKb` | {'int': 4266} |
| `chromeProcesses` | {'int': 4266} |
| `chromeProfiles` | {'int': 4266} |
| `chromeRendererMaxPssKb` | {'int': 4266} |
| `chromeRendererPssKb` | {'int': 4266} |
| `chromeRenderers` | {'int': 4266} |
| `chromeTabs` | {'int': 4266} |
| `chromeTabsProbedProfiles` | {'int': 4266} |
| `chromeUtilityPssKb` | {'int': 4266} |
| `desktopPssKb` | {'int': 4266} |
| `hostPssKb` | {'int': 4266} |
| `kind` | {'str': 4266} |
| `memAvailableKb` | {'int': 4266} |
| `memTotalKb` | {'int': 4266} |
| `otherPssKb` | {'int': 4266} |
| `processes` | {'int': 4266} |
| `pssFallbackProcesses` | {'int': 4266} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4266} |
| `boundedLogPssKb` | {'int': 4266} |
| `boxNodeOtherPssKb` | {'int': 4266} |
| `cookiePersistPssKb` | {'int': 4266} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4266} |
| `execDaemonWindowProcesses` | {'int': 4266} |
| `execDaemonWindowPssKb` | {'int': 4266} |
| `kind` | {'str': 4266} |
| `playwrightServerPssKb` | {'int': 4266} |
| `playwrightWorkerPssKb` | {'int': 4266} |
| `sandHostPssKb` | {'int': 4266} |
| `sessionSyncPssKb` | {'int': 4266} |
| `supervisorPssKb` | {'int': 4266} |
| `uaGovernorPssKb` | {'int': 4266} |
| `unrecognizedNodeProcesses` | {'int': 4266} |
| `unrecognizedNodePssKb` | {'int': 4266} |
| `webBotAuthPssKb` | {'int': 4266} |
| `windowRouterPssKb` | {'int': 4266} |
| `xfcePanelPssKb` | {'int': 4266} |
| `xvfbPssKb` | {'int': 4266} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 978} |
| `kind` | {'str': 978} |
| `source` | {'str': 978} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4266 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
