# sandbox_telemetry_parse — 2026-12-15 07:07:15 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2355827 lines=5173
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2299 |
| `process_role_sample` | 2299 |
| `store_fuse_start` | 567 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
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
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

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
| `chromeBrowserPssKb` | {'int': 2299} |
| `chromeGpuPssKb` | {'int': 2299} |
| `chromeOtherPssKb` | {'int': 2299} |
| `chromeProcesses` | {'int': 2299} |
| `chromeProfiles` | {'int': 2299} |
| `chromeRendererMaxPssKb` | {'int': 2299} |
| `chromeRendererPssKb` | {'int': 2299} |
| `chromeRenderers` | {'int': 2299} |
| `chromeTabs` | {'int': 2299} |
| `chromeTabsProbedProfiles` | {'int': 2299} |
| `chromeUtilityPssKb` | {'int': 2299} |
| `desktopPssKb` | {'int': 2299} |
| `hostPssKb` | {'int': 2299} |
| `kind` | {'str': 2299} |
| `memAvailableKb` | {'int': 2299} |
| `memTotalKb` | {'int': 2299} |
| `otherPssKb` | {'int': 2299} |
| `processes` | {'int': 2299} |
| `pssFallbackProcesses` | {'int': 2299} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2299} |
| `boundedLogPssKb` | {'int': 2299} |
| `boxNodeOtherPssKb` | {'int': 2299} |
| `cookiePersistPssKb` | {'int': 2299} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 2299} |
| `execDaemonWindowProcesses` | {'int': 2299} |
| `execDaemonWindowPssKb` | {'int': 2299} |
| `kind` | {'str': 2299} |
| `playwrightServerPssKb` | {'int': 2299} |
| `playwrightWorkerPssKb` | {'int': 2299} |
| `sandHostPssKb` | {'int': 2299} |
| `sessionSyncPssKb` | {'int': 2299} |
| `supervisorPssKb` | {'int': 2299} |
| `uaGovernorPssKb` | {'int': 2299} |
| `unrecognizedNodeProcesses` | {'int': 2299} |
| `unrecognizedNodePssKb` | {'int': 2299} |
| `webBotAuthPssKb` | {'int': 2299} |
| `windowRouterPssKb` | {'int': 2299} |
| `xfcePanelPssKb` | {'int': 2299} |
| `xvfbPssKb` | {'int': 2299} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 567} |
| `kind` | {'str': 567} |
| `source` | {'str': 567} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2299 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
