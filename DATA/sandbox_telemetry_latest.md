# sandbox_telemetry_parse — 2026-12-19 00:44:24 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6300048 lines=13673
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 6145 |
| `process_role_sample` | 6145 |
| `store_fuse_start` | 1373 |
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
| `chromeBrowserPssKb` | {'int': 6145} |
| `chromeGpuPssKb` | {'int': 6145} |
| `chromeOtherPssKb` | {'int': 6145} |
| `chromeProcesses` | {'int': 6145} |
| `chromeProfiles` | {'int': 6145} |
| `chromeRendererMaxPssKb` | {'int': 6145} |
| `chromeRendererPssKb` | {'int': 6145} |
| `chromeRenderers` | {'int': 6145} |
| `chromeTabs` | {'int': 6145} |
| `chromeTabsProbedProfiles` | {'int': 6145} |
| `chromeUtilityPssKb` | {'int': 6145} |
| `desktopPssKb` | {'int': 6145} |
| `hostPssKb` | {'int': 6145} |
| `kind` | {'str': 6145} |
| `memAvailableKb` | {'int': 6145} |
| `memTotalKb` | {'int': 6145} |
| `otherPssKb` | {'int': 6145} |
| `processes` | {'int': 6145} |
| `pssFallbackProcesses` | {'int': 6145} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 6145} |
| `boundedLogPssKb` | {'int': 6145} |
| `boxNodeOtherPssKb` | {'int': 6145} |
| `cookiePersistPssKb` | {'int': 6145} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 6145} |
| `execDaemonWindowProcesses` | {'int': 6145} |
| `execDaemonWindowPssKb` | {'int': 6145} |
| `kind` | {'str': 6145} |
| `playwrightServerPssKb` | {'int': 6145} |
| `playwrightWorkerPssKb` | {'int': 6145} |
| `sandHostPssKb` | {'int': 6145} |
| `sessionSyncPssKb` | {'int': 6145} |
| `supervisorPssKb` | {'int': 6145} |
| `uaGovernorPssKb` | {'int': 6145} |
| `unrecognizedNodeProcesses` | {'int': 6145} |
| `unrecognizedNodePssKb` | {'int': 6145} |
| `webBotAuthPssKb` | {'int': 6145} |
| `windowRouterPssKb` | {'int': 6145} |
| `xfcePanelPssKb` | {'int': 6145} |
| `xvfbPssKb` | {'int': 6145} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1373} |
| `kind` | {'str': 1373} |
| `source` | {'str': 1373} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=6145 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
