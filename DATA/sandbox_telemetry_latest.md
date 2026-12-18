# sandbox_telemetry_parse — 2026-12-18 21:44:29 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6172244 lines=13395
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6020 |
| `process_role_sample` | 6020 |
| `store_fuse_start` | 1345 |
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
| `chromeBrowserPssKb` | {'int': 6020} |
| `chromeGpuPssKb` | {'int': 6020} |
| `chromeOtherPssKb` | {'int': 6020} |
| `chromeProcesses` | {'int': 6020} |
| `chromeProfiles` | {'int': 6020} |
| `chromeRendererMaxPssKb` | {'int': 6020} |
| `chromeRendererPssKb` | {'int': 6020} |
| `chromeRenderers` | {'int': 6020} |
| `chromeTabs` | {'int': 6020} |
| `chromeTabsProbedProfiles` | {'int': 6020} |
| `chromeUtilityPssKb` | {'int': 6020} |
| `desktopPssKb` | {'int': 6020} |
| `hostPssKb` | {'int': 6020} |
| `kind` | {'str': 6020} |
| `memAvailableKb` | {'int': 6020} |
| `memTotalKb` | {'int': 6020} |
| `otherPssKb` | {'int': 6020} |
| `processes` | {'int': 6020} |
| `pssFallbackProcesses` | {'int': 6020} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6020} |
| `boundedLogPssKb` | {'int': 6020} |
| `boxNodeOtherPssKb` | {'int': 6020} |
| `cookiePersistPssKb` | {'int': 6020} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6020} |
| `execDaemonWindowProcesses` | {'int': 6020} |
| `execDaemonWindowPssKb` | {'int': 6020} |
| `kind` | {'str': 6020} |
| `playwrightServerPssKb` | {'int': 6020} |
| `playwrightWorkerPssKb` | {'int': 6020} |
| `sandHostPssKb` | {'int': 6020} |
| `sessionSyncPssKb` | {'int': 6020} |
| `supervisorPssKb` | {'int': 6020} |
| `uaGovernorPssKb` | {'int': 6020} |
| `unrecognizedNodeProcesses` | {'int': 6020} |
| `unrecognizedNodePssKb` | {'int': 6020} |
| `webBotAuthPssKb` | {'int': 6020} |
| `windowRouterPssKb` | {'int': 6020} |
| `xfcePanelPssKb` | {'int': 6020} |
| `xvfbPssKb` | {'int': 6020} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1345} |
| `kind` | {'str': 1345} |
| `source` | {'str': 1345} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6020 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
