# sandbox_telemetry_parse — 2026-12-17 15:57:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4895588 lines=10632
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4773 |
| `process_role_sample` | 4773 |
| `store_fuse_start` | 1076 |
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
| `chromeBrowserPssKb` | {'int': 4773} |
| `chromeGpuPssKb` | {'int': 4773} |
| `chromeOtherPssKb` | {'int': 4773} |
| `chromeProcesses` | {'int': 4773} |
| `chromeProfiles` | {'int': 4773} |
| `chromeRendererMaxPssKb` | {'int': 4773} |
| `chromeRendererPssKb` | {'int': 4773} |
| `chromeRenderers` | {'int': 4773} |
| `chromeTabs` | {'int': 4773} |
| `chromeTabsProbedProfiles` | {'int': 4773} |
| `chromeUtilityPssKb` | {'int': 4773} |
| `desktopPssKb` | {'int': 4773} |
| `hostPssKb` | {'int': 4773} |
| `kind` | {'str': 4773} |
| `memAvailableKb` | {'int': 4773} |
| `memTotalKb` | {'int': 4773} |
| `otherPssKb` | {'int': 4773} |
| `processes` | {'int': 4773} |
| `pssFallbackProcesses` | {'int': 4773} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4773} |
| `boundedLogPssKb` | {'int': 4773} |
| `boxNodeOtherPssKb` | {'int': 4773} |
| `cookiePersistPssKb` | {'int': 4773} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4773} |
| `execDaemonWindowProcesses` | {'int': 4773} |
| `execDaemonWindowPssKb` | {'int': 4773} |
| `kind` | {'str': 4773} |
| `playwrightServerPssKb` | {'int': 4773} |
| `playwrightWorkerPssKb` | {'int': 4773} |
| `sandHostPssKb` | {'int': 4773} |
| `sessionSyncPssKb` | {'int': 4773} |
| `supervisorPssKb` | {'int': 4773} |
| `uaGovernorPssKb` | {'int': 4773} |
| `unrecognizedNodeProcesses` | {'int': 4773} |
| `unrecognizedNodePssKb` | {'int': 4773} |
| `webBotAuthPssKb` | {'int': 4773} |
| `windowRouterPssKb` | {'int': 4773} |
| `xfcePanelPssKb` | {'int': 4773} |
| `xvfbPssKb` | {'int': 4773} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1076} |
| `kind` | {'str': 1076} |
| `source` | {'str': 1076} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4773 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
