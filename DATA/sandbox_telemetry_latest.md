# sandbox_telemetry_parse — 2026-12-16 17:08:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3842970 lines=8378
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3747 |
| `process_role_sample` | 3747 |
| `store_fuse_start` | 874 |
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
| `chromeBrowserPssKb` | {'int': 3747} |
| `chromeGpuPssKb` | {'int': 3747} |
| `chromeOtherPssKb` | {'int': 3747} |
| `chromeProcesses` | {'int': 3747} |
| `chromeProfiles` | {'int': 3747} |
| `chromeRendererMaxPssKb` | {'int': 3747} |
| `chromeRendererPssKb` | {'int': 3747} |
| `chromeRenderers` | {'int': 3747} |
| `chromeTabs` | {'int': 3747} |
| `chromeTabsProbedProfiles` | {'int': 3747} |
| `chromeUtilityPssKb` | {'int': 3747} |
| `desktopPssKb` | {'int': 3747} |
| `hostPssKb` | {'int': 3747} |
| `kind` | {'str': 3747} |
| `memAvailableKb` | {'int': 3747} |
| `memTotalKb` | {'int': 3747} |
| `otherPssKb` | {'int': 3747} |
| `processes` | {'int': 3747} |
| `pssFallbackProcesses` | {'int': 3747} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3747} |
| `boundedLogPssKb` | {'int': 3747} |
| `boxNodeOtherPssKb` | {'int': 3747} |
| `cookiePersistPssKb` | {'int': 3747} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3747} |
| `execDaemonWindowProcesses` | {'int': 3747} |
| `execDaemonWindowPssKb` | {'int': 3747} |
| `kind` | {'str': 3747} |
| `playwrightServerPssKb` | {'int': 3747} |
| `playwrightWorkerPssKb` | {'int': 3747} |
| `sandHostPssKb` | {'int': 3747} |
| `sessionSyncPssKb` | {'int': 3747} |
| `supervisorPssKb` | {'int': 3747} |
| `uaGovernorPssKb` | {'int': 3747} |
| `unrecognizedNodeProcesses` | {'int': 3747} |
| `unrecognizedNodePssKb` | {'int': 3747} |
| `webBotAuthPssKb` | {'int': 3747} |
| `windowRouterPssKb` | {'int': 3747} |
| `xfcePanelPssKb` | {'int': 3747} |
| `xvfbPssKb` | {'int': 3747} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 874} |
| `kind` | {'str': 874} |
| `source` | {'str': 874} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3747 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
