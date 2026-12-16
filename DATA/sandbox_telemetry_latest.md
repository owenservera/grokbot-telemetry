# sandbox_telemetry_parse — 2026-12-16 01:57:58 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3174189 lines=6949
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3095 |
| `process_role_sample` | 3095 |
| `store_fuse_start` | 749 |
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
| `chromeBrowserPssKb` | {'int': 3095} |
| `chromeGpuPssKb` | {'int': 3095} |
| `chromeOtherPssKb` | {'int': 3095} |
| `chromeProcesses` | {'int': 3095} |
| `chromeProfiles` | {'int': 3095} |
| `chromeRendererMaxPssKb` | {'int': 3095} |
| `chromeRendererPssKb` | {'int': 3095} |
| `chromeRenderers` | {'int': 3095} |
| `chromeTabs` | {'int': 3095} |
| `chromeTabsProbedProfiles` | {'int': 3095} |
| `chromeUtilityPssKb` | {'int': 3095} |
| `desktopPssKb` | {'int': 3095} |
| `hostPssKb` | {'int': 3095} |
| `kind` | {'str': 3095} |
| `memAvailableKb` | {'int': 3095} |
| `memTotalKb` | {'int': 3095} |
| `otherPssKb` | {'int': 3095} |
| `processes` | {'int': 3095} |
| `pssFallbackProcesses` | {'int': 3095} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3095} |
| `boundedLogPssKb` | {'int': 3095} |
| `boxNodeOtherPssKb` | {'int': 3095} |
| `cookiePersistPssKb` | {'int': 3095} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3095} |
| `execDaemonWindowProcesses` | {'int': 3095} |
| `execDaemonWindowPssKb` | {'int': 3095} |
| `kind` | {'str': 3095} |
| `playwrightServerPssKb` | {'int': 3095} |
| `playwrightWorkerPssKb` | {'int': 3095} |
| `sandHostPssKb` | {'int': 3095} |
| `sessionSyncPssKb` | {'int': 3095} |
| `supervisorPssKb` | {'int': 3095} |
| `uaGovernorPssKb` | {'int': 3095} |
| `unrecognizedNodeProcesses` | {'int': 3095} |
| `unrecognizedNodePssKb` | {'int': 3095} |
| `webBotAuthPssKb` | {'int': 3095} |
| `windowRouterPssKb` | {'int': 3095} |
| `xfcePanelPssKb` | {'int': 3095} |
| `xvfbPssKb` | {'int': 3095} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 749} |
| `kind` | {'str': 749} |
| `source` | {'str': 749} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3095 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
