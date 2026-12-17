# sandbox_telemetry_parse — 2026-12-17 06:38:16 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4463699 lines=9707
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4352 |
| `process_role_sample` | 4352 |
| `store_fuse_start` | 993 |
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
| `chromeBrowserPssKb` | {'int': 4352} |
| `chromeGpuPssKb` | {'int': 4352} |
| `chromeOtherPssKb` | {'int': 4352} |
| `chromeProcesses` | {'int': 4352} |
| `chromeProfiles` | {'int': 4352} |
| `chromeRendererMaxPssKb` | {'int': 4352} |
| `chromeRendererPssKb` | {'int': 4352} |
| `chromeRenderers` | {'int': 4352} |
| `chromeTabs` | {'int': 4352} |
| `chromeTabsProbedProfiles` | {'int': 4352} |
| `chromeUtilityPssKb` | {'int': 4352} |
| `desktopPssKb` | {'int': 4352} |
| `hostPssKb` | {'int': 4352} |
| `kind` | {'str': 4352} |
| `memAvailableKb` | {'int': 4352} |
| `memTotalKb` | {'int': 4352} |
| `otherPssKb` | {'int': 4352} |
| `processes` | {'int': 4352} |
| `pssFallbackProcesses` | {'int': 4352} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4352} |
| `boundedLogPssKb` | {'int': 4352} |
| `boxNodeOtherPssKb` | {'int': 4352} |
| `cookiePersistPssKb` | {'int': 4352} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4352} |
| `execDaemonWindowProcesses` | {'int': 4352} |
| `execDaemonWindowPssKb` | {'int': 4352} |
| `kind` | {'str': 4352} |
| `playwrightServerPssKb` | {'int': 4352} |
| `playwrightWorkerPssKb` | {'int': 4352} |
| `sandHostPssKb` | {'int': 4352} |
| `sessionSyncPssKb` | {'int': 4352} |
| `supervisorPssKb` | {'int': 4352} |
| `uaGovernorPssKb` | {'int': 4352} |
| `unrecognizedNodeProcesses` | {'int': 4352} |
| `unrecognizedNodePssKb` | {'int': 4352} |
| `webBotAuthPssKb` | {'int': 4352} |
| `windowRouterPssKb` | {'int': 4352} |
| `xfcePanelPssKb` | {'int': 4352} |
| `xvfbPssKb` | {'int': 4352} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 993} |
| `kind` | {'str': 993} |
| `source` | {'str': 993} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4352 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
