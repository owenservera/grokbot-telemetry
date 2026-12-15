# sandbox_telemetry_parse — 2026-12-16 00:08:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3098949 lines=6784
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3022 |
| `process_role_sample` | 3022 |
| `store_fuse_start` | 730 |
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
| `chromeBrowserPssKb` | {'int': 3022} |
| `chromeGpuPssKb` | {'int': 3022} |
| `chromeOtherPssKb` | {'int': 3022} |
| `chromeProcesses` | {'int': 3022} |
| `chromeProfiles` | {'int': 3022} |
| `chromeRendererMaxPssKb` | {'int': 3022} |
| `chromeRendererPssKb` | {'int': 3022} |
| `chromeRenderers` | {'int': 3022} |
| `chromeTabs` | {'int': 3022} |
| `chromeTabsProbedProfiles` | {'int': 3022} |
| `chromeUtilityPssKb` | {'int': 3022} |
| `desktopPssKb` | {'int': 3022} |
| `hostPssKb` | {'int': 3022} |
| `kind` | {'str': 3022} |
| `memAvailableKb` | {'int': 3022} |
| `memTotalKb` | {'int': 3022} |
| `otherPssKb` | {'int': 3022} |
| `processes` | {'int': 3022} |
| `pssFallbackProcesses` | {'int': 3022} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3022} |
| `boundedLogPssKb` | {'int': 3022} |
| `boxNodeOtherPssKb` | {'int': 3022} |
| `cookiePersistPssKb` | {'int': 3022} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 3022} |
| `execDaemonWindowProcesses` | {'int': 3022} |
| `execDaemonWindowPssKb` | {'int': 3022} |
| `kind` | {'str': 3022} |
| `playwrightServerPssKb` | {'int': 3022} |
| `playwrightWorkerPssKb` | {'int': 3022} |
| `sandHostPssKb` | {'int': 3022} |
| `sessionSyncPssKb` | {'int': 3022} |
| `supervisorPssKb` | {'int': 3022} |
| `uaGovernorPssKb` | {'int': 3022} |
| `unrecognizedNodeProcesses` | {'int': 3022} |
| `unrecognizedNodePssKb` | {'int': 3022} |
| `webBotAuthPssKb` | {'int': 3022} |
| `windowRouterPssKb` | {'int': 3022} |
| `xfcePanelPssKb` | {'int': 3022} |
| `xvfbPssKb` | {'int': 3022} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 730} |
| `kind` | {'str': 730} |
| `source` | {'str': 730} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3022 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
