# sandbox_telemetry_parse — 2026-12-17 21:35:01 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5146154 lines=11173
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 5017 |
| `process_role_sample` | 5017 |
| `store_fuse_start` | 1129 |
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
| `chromeBrowserPssKb` | {'int': 5017} |
| `chromeGpuPssKb` | {'int': 5017} |
| `chromeOtherPssKb` | {'int': 5017} |
| `chromeProcesses` | {'int': 5017} |
| `chromeProfiles` | {'int': 5017} |
| `chromeRendererMaxPssKb` | {'int': 5017} |
| `chromeRendererPssKb` | {'int': 5017} |
| `chromeRenderers` | {'int': 5017} |
| `chromeTabs` | {'int': 5017} |
| `chromeTabsProbedProfiles` | {'int': 5017} |
| `chromeUtilityPssKb` | {'int': 5017} |
| `desktopPssKb` | {'int': 5017} |
| `hostPssKb` | {'int': 5017} |
| `kind` | {'str': 5017} |
| `memAvailableKb` | {'int': 5017} |
| `memTotalKb` | {'int': 5017} |
| `otherPssKb` | {'int': 5017} |
| `processes` | {'int': 5017} |
| `pssFallbackProcesses` | {'int': 5017} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 5017} |
| `boundedLogPssKb` | {'int': 5017} |
| `boxNodeOtherPssKb` | {'int': 5017} |
| `cookiePersistPssKb` | {'int': 5017} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 5017} |
| `execDaemonWindowProcesses` | {'int': 5017} |
| `execDaemonWindowPssKb` | {'int': 5017} |
| `kind` | {'str': 5017} |
| `playwrightServerPssKb` | {'int': 5017} |
| `playwrightWorkerPssKb` | {'int': 5017} |
| `sandHostPssKb` | {'int': 5017} |
| `sessionSyncPssKb` | {'int': 5017} |
| `supervisorPssKb` | {'int': 5017} |
| `uaGovernorPssKb` | {'int': 5017} |
| `unrecognizedNodeProcesses` | {'int': 5017} |
| `unrecognizedNodePssKb` | {'int': 5017} |
| `webBotAuthPssKb` | {'int': 5017} |
| `windowRouterPssKb` | {'int': 5017} |
| `xfcePanelPssKb` | {'int': 5017} |
| `xvfbPssKb` | {'int': 5017} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 1129} |
| `kind` | {'str': 1129} |
| `source` | {'str': 1129} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=5017 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
