# sandbox_telemetry_parse — 2026-12-17 00:13:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4165077 lines=9067
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4061 |
| `process_role_sample` | 4061 |
| `store_fuse_start` | 935 |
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
| `chromeBrowserPssKb` | {'int': 4061} |
| `chromeGpuPssKb` | {'int': 4061} |
| `chromeOtherPssKb` | {'int': 4061} |
| `chromeProcesses` | {'int': 4061} |
| `chromeProfiles` | {'int': 4061} |
| `chromeRendererMaxPssKb` | {'int': 4061} |
| `chromeRendererPssKb` | {'int': 4061} |
| `chromeRenderers` | {'int': 4061} |
| `chromeTabs` | {'int': 4061} |
| `chromeTabsProbedProfiles` | {'int': 4061} |
| `chromeUtilityPssKb` | {'int': 4061} |
| `desktopPssKb` | {'int': 4061} |
| `hostPssKb` | {'int': 4061} |
| `kind` | {'str': 4061} |
| `memAvailableKb` | {'int': 4061} |
| `memTotalKb` | {'int': 4061} |
| `otherPssKb` | {'int': 4061} |
| `processes` | {'int': 4061} |
| `pssFallbackProcesses` | {'int': 4061} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4061} |
| `boundedLogPssKb` | {'int': 4061} |
| `boxNodeOtherPssKb` | {'int': 4061} |
| `cookiePersistPssKb` | {'int': 4061} **REDACT values** |
| `execDaemonPrimaryPssKb` | {'int': 4061} |
| `execDaemonWindowProcesses` | {'int': 4061} |
| `execDaemonWindowPssKb` | {'int': 4061} |
| `kind` | {'str': 4061} |
| `playwrightServerPssKb` | {'int': 4061} |
| `playwrightWorkerPssKb` | {'int': 4061} |
| `sandHostPssKb` | {'int': 4061} |
| `sessionSyncPssKb` | {'int': 4061} |
| `supervisorPssKb` | {'int': 4061} |
| `uaGovernorPssKb` | {'int': 4061} |
| `unrecognizedNodeProcesses` | {'int': 4061} |
| `unrecognizedNodePssKb` | {'int': 4061} |
| `webBotAuthPssKb` | {'int': 4061} |
| `windowRouterPssKb` | {'int': 4061} |
| `xfcePanelPssKb` | {'int': 4061} |
| `xvfbPssKb` | {'int': 4061} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 935} |
| `kind` | {'str': 935} |
| `source` | {'str': 935} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4061 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
