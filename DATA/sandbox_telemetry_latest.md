# sandbox_telemetry_parse — 2026-12-17 15:01:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4853449 lines=10541
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4732 |
| `process_role_sample` | 4732 |
| `store_fuse_start` | 1067 |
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
| `chromeBrowserPssKb` | {'int': 4732} |
| `chromeGpuPssKb` | {'int': 4732} |
| `chromeOtherPssKb` | {'int': 4732} |
| `chromeProcesses` | {'int': 4732} |
| `chromeProfiles` | {'int': 4732} |
| `chromeRendererMaxPssKb` | {'int': 4732} |
| `chromeRendererPssKb` | {'int': 4732} |
| `chromeRenderers` | {'int': 4732} |
| `chromeTabs` | {'int': 4732} |
| `chromeTabsProbedProfiles` | {'int': 4732} |
| `chromeUtilityPssKb` | {'int': 4732} |
| `desktopPssKb` | {'int': 4732} |
| `hostPssKb` | {'int': 4732} |
| `kind` | {'str': 4732} |
| `memAvailableKb` | {'int': 4732} |
| `memTotalKb` | {'int': 4732} |
| `otherPssKb` | {'int': 4732} |
| `processes` | {'int': 4732} |
| `pssFallbackProcesses` | {'int': 4732} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4732} |
| `boundedLogPssKb` | {'int': 4732} |
| `boxNodeOtherPssKb` | {'int': 4732} |
| `cookiePersistPssKb` | {'int': 4732} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4732} |
| `execDaemonWindowProcesses` | {'int': 4732} |
| `execDaemonWindowPssKb` | {'int': 4732} |
| `kind` | {'str': 4732} |
| `playwrightServerPssKb` | {'int': 4732} |
| `playwrightWorkerPssKb` | {'int': 4732} |
| `sandHostPssKb` | {'int': 4732} |
| `sessionSyncPssKb` | {'int': 4732} |
| `supervisorPssKb` | {'int': 4732} |
| `uaGovernorPssKb` | {'int': 4732} |
| `unrecognizedNodeProcesses` | {'int': 4732} |
| `unrecognizedNodePssKb` | {'int': 4732} |
| `webBotAuthPssKb` | {'int': 4732} |
| `windowRouterPssKb` | {'int': 4732} |
| `xfcePanelPssKb` | {'int': 4732} |
| `xvfbPssKb` | {'int': 4732} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1067} |
| `kind` | {'str': 1067} |
| `source` | {'str': 1067} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4732 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
